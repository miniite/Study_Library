---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality/03_Step_3_Add_reranking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search retrieval quality guide - Step 3: Add reranking

[← Step 2: Implement metadata filtering](<02_Step_2_Implement_metadata_filterin.md>) · [Step 4: Improve data preparation →](<04_Step_4_Improve_data_preparation.md>) · section 3/7 of [AI Search retrieval quality guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Improve Databricks AI Search retrieval quality for RAG, search, and matching using hybrid search, metadata filtering, reranking, and better data preparation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**One-line change for ~15% quality improvement.**

Databricks provides a [built-in reranker](https://www.databricks.com/blog/reranking-mosaic-ai-vector-search-faster-smarter-retrieval-rag-agents) that's perfect for RAG agents.

**Impact on metrics**:

- Boosts precision by achieving high recall with fewer candidates.
- Works best when combined with techniques like hybrid search and filtering.

### Implementation

```python
# Python SDK
results = index.similarity_search(
    query_text="How to create an AI Search index",
    num_results=10,
    columns=["id", "text", "parent_doc_summary"],
    reranker={
        "model": "databricks_reranker",
        "parameters": {
            "columns_to_rerank": ["text", "parent_doc_summary"]
        }
    }
)
```

For more information, see [Rerank query results](<../query_ai_search/_index.md>).

### When to use

**Perfect for**:

- RAG agents (latency is dominated by LLM generation).
- Quality-first applications.
- Low-to-moderate QPS (~5 QPS out of the box).

**Built-in reranker not suitable for**:

- High QPS applications (>5 QPS without additional scaling).
- Real-time search bars requiring <100 msec latency.
- Applications where sub-second reranking time is unacceptable.

**Performance**: Reranks 50 results in under 1 second in typical workloads. As fast as ~250 msec for shorter chunks.

### For low-latency/non-RAG use cases

Reranking can still provide significant quality improvements for search bars and high-QPS applications - you just need a faster reranker. Consider deploying a lightweight reranking model (for example, `cross-encoder/ms-marco-TinyBERT-L-2-v2`) as a [custom model on Databricks Model Serving](<../../15_Machine_learning/custom_models/_index.md>) for sub-100 msec reranking.
