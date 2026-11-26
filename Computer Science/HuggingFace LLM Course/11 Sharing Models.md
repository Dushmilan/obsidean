---
date: 2026-09-14
type: concept
course: HF-LLM-Course
chapter: "04"
section: "4.1 Sharing models on the Hub"
tags: [hf, hub, sharing, inference-api, model-card]
checkpoint: "bert-base-uncased"
transformers: ">=4.40.0"
---

The Hugging Face Hub is a hosted Git remote for ML artifacts: pushing a model uploads `config.json` + `model.safetensors` (+ tokenizer) as versioned commits, renders a model card, and auto-deploys a runnable Inference API widget — so anyone can reuse your checkpoint in two lines.

**The Intuition:** Think of the Hub as GitHub that can also cook. You push a recipe (weights + config + card) like any repo, and the kitchen (Inference API) immediately starts serving tastings to visitors — no redeploy, no demo server to babysit.

**The Math / Mechanism:**

| Piece | What it is | Notes |
|-------|-----------|-------|
| Model repo | Git repo per model (`username/model-name`) | Versioned, reproducible; works for Transformers, Flair, AllenNLP, speech (`pyannote`), vision (`timm`) — not just NLP |
| `config.json` | Architecture + metadata | Lets `AutoModel` guess the right class on download |
| `model.safetensors` | The weights (successor to `pytorch_model.bin`) | Loaded with `from_pretrained(repo_id)` |
| Model card | `README.md` with metadata + eval results | What makes the model discoverable and trustworthy |
| Inference API | Hosted widget auto-deployed per public model | Try custom inputs straight on the model page; free for public models, paid plans for private |

**Worked example — share the Ch.3 checkpoint:**

```python
from transformers import AutoTokenizer, AutoModelForSequenceClassification

checkpoint = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(checkpoint)
model = AutoModelForSequenceClassification.from_pretrained(checkpoint, num_labels=2)

# login once: huggingface-cli login  (or notebook_login())
model.push_to_hub("my-mrpc-model")
tokenizer.push_to_hub("my-mrpc-model")
# → username/my-mrpc-model on the Hub, Inference API live

# anyone reuses it in two lines:
# model = AutoModelForSequenceClassification.from_pretrained("username/my-mrpc-model")
```

The `Trainer` from [[10 Fine Tuning]] can push directly too (`push_to_hub=True` in `TrainingArguments`, or `trainer.push_to_hub()` after training).

**Common pitfalls:**
- Pushing without logging in → auth error; run `huggingface-cli login` (or `notebook_login()`) first
- No model card → your model is invisible and untrusted; document data, eval scores, intended use
- Assuming `pytorch_model.bin` — current saves are `model.safetensors`; both load via `from_pretrained`, but don't hand-edit filenames
- Expecting the widget for private/gated models to behave like public ones — access controls apply to inference as well

**Try it / Check yourself:**
- Push your Ch.3 MRPC model, open its page, and run the Inference widget on a paraphrase vs non-paraphrase pair — do the scores match your local `trainer.evaluate()`?
- `git clone` your model repo: which files arrived, and which one would you read to know the architecture without loading weights?

**AI Context:** This file covers HF LLM Course Ch.4 — Hub repos as Git, `push_to_hub()` for model + tokenizer, model cards, hosted Inference API, free public vs paid private. Prereq [[10 Fine Tuning]] (something worth sharing) → Next [[12 Datasets Deep Dive]] (the datasets half of the Hub). Connects to [[09 Using Transformers]] (`save_pretrained` / `push_to_hub` mechanics).

---
Source: https://huggingface.co/learn/llm-course/chapter4/1 (verified 2026-09-14)
Key Paper: ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762)
Hub: `huggingface-cli login` → `model.push_to_hub()` / `tokenizer.push_to_hub()` — `config.json` + `model.safetensors`
Up: [[HuggingFace LLM Course_Index]]


**Up:** [[HuggingFace LLM Course_Index]] · [[Computer-Science_Index]]
