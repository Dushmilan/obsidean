---
date: 2026-09-14
type: concept
course: HF-LLM-Course
chapter: "03"
section: "3.1 Fine-tuning a model"
tags: [hf, transformers, fine-tuning, trainer, accelerate, glue]
checkpoint: "bert-base-uncased"
transformers: ">=4.40.0"
---

Fine-tuning adapts a pretrained checkpoint to one task by continuing training on labelled data: preprocess a Hub dataset, attach a task head, and train — either with the high-level `Trainer` API or a hand-written loop (optionally distributed via 🤗 Accelerate).

**The Intuition:** Think of the pretrained model as a chef who already knows every technique but has never worked your restaurant's menu. Fine-tuning is the two-week stage: same chef, your recipes (GLUE MRPC paraphrase pairs), your plating rules (a 2-label head) — and at the end they cook your menu, not every cuisine.

**The Math / Mechanism:**

### 1. Preprocess once — `map` + dynamic padding

```python
from datasets import load_dataset
from transformers import AutoTokenizer, DataCollatorWithPadding

raw_datasets = load_dataset("glue", "mrpc")
checkpoint = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(checkpoint)

def tokenize_function(example):
    return tokenizer(example["sentence1"], example["sentence2"], truncation=True)

tokenized_datasets = raw_datasets.map(tokenize_function, batched=True)
data_collator = DataCollatorWithPadding(tokenizer=tokenizer)
```

| Step | Code | Meaning |
|------|------|---------|
| Load | `load_dataset("glue", "mrpc")` | `DatasetDict` with `train` / `validation` / `test` splits |
| Tokenize | `map(tokenize_function, batched=True)` | Adds `input_ids` + `attention_mask` (+ `token_type_ids` for BERT); `truncation=True` caps at model max |
| Collate | `DataCollatorWithPadding` | Pads each batch to its longest sequence at collate time — no wasted compute on global max length |

### 2. Train the easy way — `Trainer`

```python
from transformers import AutoModelForSequenceClassification, TrainingArguments, Trainer
import evaluate

model = AutoModelForSequenceClassification.from_pretrained(checkpoint, num_labels=2)
metric = evaluate.load("glue", "mrpc")

def compute_metrics(eval_pred):
    logits, labels = eval_pred
    predictions = logits.argmax(axis=-1)
    return metric.compute(predictions=predictions, references=labels)

args = TrainingArguments("bert-mrpc", evaluation_strategy="epoch",
                         save_strategy="epoch", learning_rate=2e-5,
                         per_device_train_batch_size=8, num_train_epochs=3)
trainer = Trainer(model, args, train_dataset=tokenized_datasets["train"],
                  eval_dataset=tokenized_datasets["validation"],
                  tokenizer=tokenizer, data_collator=data_collator,
                  compute_metrics=compute_metrics)
trainer.train()
trainer.evaluate()  # → {'eval_accuracy': ~0.84, 'eval_f1': ~0.89}
```

`Trainer` handles device placement, batching, logging, checkpointing, and the eval loop. Metrics come from 🤗 Evaluate (`accuracy` + `f1` for MRPC); `predict()` on the test split works the same way.

### 3. Train by hand — the full loop

```python
from torch.utils.data import DataLoader
from torch.optim import AdamW
from transformers import get_scheduler
import torch

tokenized_datasets = tokenized_datasets.remove_columns(["sentence1", "sentence2", "idx"])
tokenized_datasets = tokenized_datasets.rename_column("label", "labels")
tokenized_datasets.set_format("torch")

train_dl = DataLoader(tokenized_datasets["train"], shuffle=True, batch_size=8, collate_fn=data_collator)
eval_dl = DataLoader(tokenized_datasets["validation"], batch_size=8, collate_fn=data_collator)

optimizer = AdamW(model.parameters(), lr=5e-5)
lr_scheduler = get_scheduler("linear", optimizer=optimizer,
                             num_warmup_steps=0,
                             num_training_steps=3 * len(train_dl))

device = torch.device("cuda") if torch.cuda.is_available() else torch.device("cpu")
model.to(device)
model.train()
for epoch in range(3):
    for batch in train_dl:
        batch = {k: v.to(device) for k, v in batch.items()}
        loss = model(**batch).loss
        loss.backward()
        optimizer.step(); lr_scheduler.step(); optimizer.zero_grad()
```

Eval mirrors it: `model.eval()` + `torch.no_grad()`, `argmax` logits, accumulate with `metric.add_batch()`, finish with `metric.compute()`. Models return `loss` automatically whenever `labels` are in the batch.

### 4. Go distributed — Accelerate (4 lines)

```python
from accelerate import Accelerator

accelerator = Accelerator()
train_dl, eval_dl, model, optimizer = accelerator.prepare(train_dl, eval_dl, model, optimizer)
# ... same loop, but loss.backward() → accelerator.backward(loss),
# and drop the manual .to(device) calls
```

`accelerator.prepare()` wraps everything for multi-GPU/TPU; launch with `accelerate config` then `accelerate launch train.py` (or `notebook_launcher()` in Colab).

**Worked example — MRPC paraphrase check:**

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification

checkpoint = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(checkpoint)
model = AutoModelForSequenceClassification.from_pretrained(checkpoint, num_labels=2)

inputs = tokenizer("The weather is nice today.", "Today the weather is nice.",
                   truncation=True, return_tensors="pt")
outputs = model(**inputs)
# → logits shape: [1, 2] (before training: random head; after §2/§3: paraphrase signal)
```

**Common pitfalls:**
- Forgetting `truncation=True` in `tokenize_function` → crash on sequences past model max
- Leaving `sentence1/sentence2/idx` columns in for the manual loop → model chokes on unexpected keys (remove + rename `label` → `labels` + `set_format("torch")`)
- Padding to global max instead of using `DataCollatorWithPadding` → slow training on mostly-short batches
- Evaluating without `model.eval()` + `torch.no_grad()` → dropout active, wasted memory, wrong numbers
- Wrong scheduler steps (`num_training_steps ≠ epochs × len(train_dl)`) → learning rate hits zero too early or never decays

**Try it / Check yourself:**
- Replicate the §2 `Trainer` run, then redo it with the §3 manual loop — do `eval_accuracy`/`eval_f1` land in the same ballpark (~0.84 / ~0.89)?
- Swap MRPC for SST-2 (`load_dataset("glue", "sst2")`): what changes in `num_labels`, the tokenize function (single sentence), and the metric?
- Add `torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)` before `optimizer.step()` — does training get more stable?

**AI Context:** This file covers HF LLM Course Ch.3 — GLUE preprocessing (`map`, dynamic padding), `Trainer` + `TrainingArguments` + 🤗 Evaluate metrics, the from-scratch loop (dataloaders, AdamW, linear scheduler, eval loop), and Accelerate distribution. Prereq [[09 Using Transformers]] (tokenizer/batching/masks) → Next [[11 Sharing Models]] (push the fine-tuned checkpoint). Connects to [[03 How Transformers Work]] (heads/loss).

---
Source: https://huggingface.co/learn/llm-course/chapter3/1 (sections 1–7: Intro → processing → Trainer → full loop → Accelerate, verified 2026-09-14)
Key Paper: ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762)
Hub: `huggingface-cli login` → `trainer.push_to_hub()` — see [[11 Sharing Models]]
Up: [[HuggingFace LLM Course_Index]]


**Up:** [[HuggingFace LLM Course_Index]] · [[Computer-Science_Index]]
