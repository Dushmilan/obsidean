---
date: 2026-09-14
type: concept
course: HF-LLM-Course
chapter: "05"
section: "5.1 The Datasets library deep-dive"
tags: [hf, datasets, arrow, streaming, faiss, semantic-search]
checkpoint: "sentence-transformers/multi-qa-mpnet-base-dot-v1"
transformers: ">=4.40.0"
---

🤗 Datasets is the data layer behind fine-tuning: datasets load as memory-mapped Arrow tables (not RAM copies), and one fluent API — `select` / `filter` / `map` / `sort` / `shuffle` / `train_test_split` — slices, transforms, streams, and ships them, up to semantic search with a FAISS index.

**The Intuition:** Think of a Dataset as a library with a card catalogue, not a pile of books on your desk. The books (Arrow files) stay on the shelves (disk); the catalogue lets you filter, reorder, and photocopy pages (`filter`/`sort`/`map`) without carrying the whole library home — and `streaming=True` is inter-library loan for collections bigger than your building.

**The Math / Mechanism:**

### 1. Slice and dice — the core verbs

```python
from datasets import load_dataset

ds = load_dataset("glue", "mrpc", split="train")
ds[0]                          # one row (dict)
ds.select([0, 1, 2])           # rows by index
ds.filter(lambda x: x["label"] == 1)          # keep paraphrases
ds.sort("idx")                 # order by column
ds.shuffle(seed=42)            # reproducible shuffle
ds.train_test_split(test_size=0.1)            # → DatasetDict(train/test)
ds.remove_columns(["idx"])     # drop what the model never sees
ds.rename_column("label", "labels")           # match model forward signature
ds.set_format("torch")         # return tensors instead of lists
```

Need Pandas? `ds.set_format("pandas")` / `df = ds[:]` for `explode`-style ops, then `Dataset.from_pandas(df)` back — the Ch.5 FAISS walkthrough does exactly this to explode one-row-per-comment.

### 2. Transform at scale — `map` (batched)

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

def tokenize(batch):
    return tokenizer(batch["sentence1"], batch["sentence2"], truncation=True)

ds = ds.map(tokenize, batched=True, remove_columns=["sentence1", "sentence2", "idx"])
```

`map` is cached and batched; new columns (e.g. `comment_length`, concatenated `text`) are computed the same way. This is the same call [[10 Fine Tuning]] uses — Ch.5 just shows everything around it.

### 3. Big data — Arrow + streaming

| Problem | Answer |
|---------|--------|
| Dataset melts RAM | Arrow memory-mapping: columns read from disk on access, near-zero load cost |
| Even disk won't hold it / download too slow | `load_dataset(..., streaming=True)` — iterate without downloading; pair with `shuffle(buffer_size=...)` |
| Custom files, no Hub script | `load_dataset("csv"/"json"/"text"/"parquet", data_files=...)` — local builders work offline |
| Save progress | `ds.save_to_disk(dir)` → `load_from_disk(dir)`; publish with `ds.push_to_hub(repo_id)` |

### 4. Capstone — semantic search with FAISS

```python
from transformers import AutoTokenizer, AutoModel
from datasets import Dataset
import torch

model_ckpt = "sentence-transformers/multi-qa-mpnet-base-dot-v1"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = AutoModel.from_pretrained(model_ckpt)

def cls_pooling(out):
    return out.last_hidden_state[:, 0]

def get_embeddings(texts):
    enc = tokenizer(texts, padding=True, truncation=True, return_tensors="pt")
    with torch.no_grad():
        return cls_pooling(model(**enc))

emb_ds = comments_ds.map(lambda x: {"embeddings": get_embeddings(x["text"]).numpy()[0]})
emb_ds.add_faiss_index(column="embeddings")
scores, samples = emb_ds.get_nearest_examples("embeddings", get_embeddings(["How can I load a dataset offline?"]).numpy(), k=5)
# → top hits point at the "offline mode" GitHub issues, ranked by dot-product overlap
```

Pooling turns per-token vectors into one 768-d sentence vector; FAISS indexes them for nearest-neighbour lookup. Query embedding vs corpus = semantic (not keyword) search.

**Worked example — offline-capable custom data:**

```python
from datasets import load_dataset

# local CSVs, no Hub script, no internet needed:
ds = load_dataset("csv", data_files={"train": "train.csv", "test": "test.csv"})
ds = ds.filter(lambda x: x["text"] and len(x["text"]) > 0)
ds.push_to_hub("username/my-dataset")  # share like a model — see [[11 Sharing Models]]
```

**Common pitfalls:**
- Forgetting `batched=True` in `map` with a batch-style function → cryptic shape errors
- `shuffle()` without seed before a split → unreproducible train/test boundaries
- Materialising a streamed dataset (`list(ds)` / `ds[:]`) → re-downloads everything into RAM, defeating the point
- Embeddings as torch tensors in the FAISS column → must be NumPy (`datasets` requires it for indexing)
- Short/noise rows (one-word comments) poisoning search → filter on length before embedding (the walkthrough uses >15 words)

**Try it / Check yourself:**
- Redo the FAISS walkthrough with your own query (e.g. "streaming large datasets") — do the top-5 URLs look relevant? Push `k` to 10: does recall improve?
- Reimplement the Pandas `explode("comments")` with pure `Dataset.map` batch mapping — hint: return lists of values per key
- Stream a large dataset with `streaming=True`, take 100 rows, and compare peak RAM vs a full download

**AI Context:** This file covers HF LLM Course Ch.5 — select/filter/sort/shuffle/split, batched `map`, Arrow memory-mapping, streaming, local builders, `save_to_disk`/`push_to_hub`, and the FAISS semantic-search capstone. Prereq [[10 Fine Tuning]] (where `map` first appeared) → Next Ch.6 tokenizers-in-depth. Connects to [[09 Using Transformers]] (the tokenizer/embedding calls reused here).

---
Source: https://huggingface.co/learn/llm-course/chapter5/1 (sections 1–6: Intro → slicing → mapping → big data → create/push → FAISS search, verified 2026-09-14)
Key Paper: ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762)
Hub: `ds.push_to_hub("username/my-dataset")` ; `load_dataset("username/my-dataset", streaming=True)`
Up: [[HuggingFace LLM Course_Index]]


**Up:** [[HuggingFace LLM Course_Index]] · [[Computer-Science_Index]]
