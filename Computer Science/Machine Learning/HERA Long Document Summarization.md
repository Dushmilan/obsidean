# HERA — Long Document Summarization via Context Packaging and Reordering

HERA is a long document summarization framework that improves LLM performance by first segmenting a document by its semantic structure, retrieving event-related text segments, reordering them into a logical sequence, and then using an LLM to generate summaries from the reordered context.

## The Intuition

Long-form documents challenge LLMs because relevant information is scattered and narrative order is messy. HERA solves this by (1) segmenting the document into paragraph-level units, (2) generating sentence-long local summaries as retrieval keys, (3) selecting top-ranked segments per event, (4) reordering those segment bags with a sentence-reordering model, and (5) generating and aggregating summaries from the reordered context. The key insight: reducing irrelevant content and restoring logical order lets the LLM focus on what matters.

## Context Packaging

1. **Segmentation** — The original document is divided into paragraph-level text segments.
2. **Key Generation** — A small summarization model produces sentence-length local summaries for each segment; these serve as retrieval keys.
3. **Event-focused Retrieval** — An LLM retrieves the top-ranked segments related to each event, combining them into a "segment bag." If partial abstracts remain too long, they are split into finer parts.
4. **Selection** — Only the most relevant segments survive into the segment bag, filtering out noise.

## Context Reordering

1. **Reordering model** — A state-of-the-art sentence reordering model (e.g., NAON) uses graph neural networks or Transformers to extract co-occurrence and semantic relationships between summary sentences.
2. **Ordering by summary sentences** — Paragraphs are reordered according to the summary-sentence order, speeding up the sorting process.
3. **Summary generation** — The LLM generates summaries for the reordered segment bag.
4. **Aggregation** — Summaries of individual events are combined into an overall document summary.

The packaged context retains only event-relevant content, preventing the LLM from being misled by irrelevant information. The reordered context promotes more accurate information utilization.

## Evaluation & experiments (from Temp.md)

**ROUGE-2** — Measures the overlap of two-word (bigram) sequences between a computer-generated text and a human-written reference text. ROUGE-2 scores assess n-gram coverage in generated summaries.

**LEAD advantage** — A baseline extractive method that selects the first `k` sentences from the document. HERA consistently outperforms LEAD across model sizes, demonstrating that abstractive packaging and reordering provide genuine improvement beyond simple extraction.

**Model/prompt experiment table** — Comparing baseline, simple prompt, fancy prompt, and capped/configurations, HERA dominates: it wins or ties for best performance across all model sizes and prompt styles, while LEAD only wins in the "Simple prompt / small model" cell. Fancy prompts rarely improve over simple ones, and increasing context size or adding caps/styles yields marginal gains for all methods.

**Key takeaway:** HERA's packaging-and-reordering framework outperforms both extractive baselines (LEAD) and vanilla LLM summarization across all model sizes and prompt styles, without requiring fine-tuning or additional resources.

## Common traps

- Assuming longer context always helps — HERA shows diminishing returns when context size increases beyond a point
- Over-relying on fancy prompts — simple prompts combined with HERA's structural approach dominate
- Confusing extractive baselines with abstractive improvement — LEAD's win only in one cell (simple prompt, small model) does not indicate superiority
- Treating ROUGE-2 as the sole metric — faithfulness and BERTScore also matter, especially for long documents

**Takeaway:** HERA's context packaging and reordering framework is robustly superior to extractive baselines and vanilla LLM summarization across all tested conditions, without needing fine-tuning or extra resources.

## Practice (try before peeking)

<details>
<summary>Extract ROUGE-2 definition</summary>

ROUGE-2 measures bigram overlap between system and reference text. It counts the maximum number of n-gram co-occurrences in a reference, regardless of order, and divides by the system bigram count.
</details>

**Up:** [[Machine Learning_Index]] · [[Computer-Science_Index]]