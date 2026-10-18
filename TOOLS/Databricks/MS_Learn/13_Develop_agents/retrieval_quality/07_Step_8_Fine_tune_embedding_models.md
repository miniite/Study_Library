---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality/07_Step_8_Fine_tune_embedding_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search retrieval quality guide - Step 8: Fine-tune embedding models

[← Step 6: Advanced prompting techniques](<06_Step_6_Advanced_prompting_techniqu.md>) · [overview ↑](<_index.md>) · section 7/7 of [AI Search retrieval quality guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Improve Databricks AI Search retrieval quality for RAG, search, and matching using hybrid search, metadata filtering, reranking, and better data preparation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### First: Diagnose if you have an embedding problem

**Quick test**: Compare GTE vs OpenAI embeddings on Databricks.

```python
# Test with both embedding models
# Databricks native: gte-large-en-v1.5
gte_results = gte_index.similarity_search(query)

# OpenAI: text-embedding-3-large (3072 dims)
openai_results = openai_index.similarity_search(query)

# If OpenAI text-embedding-3-large significantly outperforms GTE:
# - Fine-tuning a smaller model could match or exceed OpenAI quality
# - You have an embedding model problem, not a data problem
```

**Interpretation**:

- If `text-embedding-3-large` performs much better than `gte-large-en`, consider fine-tuning. You can achieve similar quality with smaller model.
- If `text-embedding-3-large` performs approximately the same as `gte-large-en`, your problem isn't the embedding model. Focus on other optimizations.

### When to fine-tune

Important

Fine-tuning should be considered a last resort and should only be considered when the following criteria are met:

1. You've tried Steps 1-7.
2. OpenAI significantly outperforms GTE in your tests.
3. You have domain-specific vocabulary or use case.

Note

You don't need labeled training data - you can use synthetic data generation as shown in Databricks' embedding fine-tuning blog.
