# Example Concept Article: RAG Failure Modes

_This is a sanitized example showing the format of a compiled wiki article. In a real build, this would contain your domain-specific content synthesized from your sources._

---

## What This Article Covers

The documented failure patterns in RAG (Retrieval Augmented Generation) systems — what goes wrong, why, and how to fix it. Useful for anyone designing or debugging RAG products.

## Key Concepts

### Failure Type 1: Retrieval Failures
**When wrong chunks are retrieved.**

Examples:
- Duplicate chunk retrieval: same chunk retrieved multiple times, crowding out diverse context
- Embedding model mismatch: model not trained on domain vocabulary misses relevant content
- Missing lexical search: pure dense retrieval misses exact keyword matches

Fix: Add deduplication, use hybrid retrieval (dense + BM25).

### Failure Type 2: Generation Failures
**When retrieved chunks are correct but the answer is still wrong.**

Examples:
- Hallucination: model invents claims not in retrieved context
- Early-document bias: model ignores middle-position content (Stanford "Lost in the Middle")
- Parametric override: model uses training data instead of retrieved context

Fix: Reranking, source-anchored prompting, confidence scoring.

## PM Angles

- When asked "what can go wrong with RAG?" — use the 2x2: retrieval failures vs. generation failures
- Separate `retrieval_score` from `quality_score` when diagnosing: different layers, different fixes
- The failure modes you know from real projects are more valuable than the ones you've read about

## Sources

- [Your source file 1]
- [Research paper or article]
