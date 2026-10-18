---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality/01_Prerequisites_Establish_evaluation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search retrieval quality guide - Prerequisites: Establish evaluation framework

[← overview](<_index.md>) · [Step 2: Implement metadata filtering →](<02_Step_2_Implement_metadata_filterin.md>) · section 1/7 of [AI Search retrieval quality guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Improve Databricks AI Search retrieval quality for RAG, search, and matching using hybrid search, metadata filtering, reranking, and better data preparation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before optimizing retrieval quality, you **must** have a reproducible evaluation system.

Important

If you don't have evaluation in place, stop here and set it up first. Optimizing without measurement is guesswork.

### Define latency requirements

Establish clear latency targets based on your use case:

- **RAG agents**: Time to First Token (TTFT) target (for example, <2 sec)
- **Search bars**: End-to-end latency to display results (for example, <100 msec)

Any optimization you try must meet these requirements.

### Set up automated evaluation

Use one or more of the following approaches:

- **Existing golden dataset**: Use your labeled query-answer pairs.
- **Synthetic evaluation set**: Use [Databricks synthetic data generation](<../synthesize_evaluation_set/_index.md>) to auto-generate test cases from your documents.
- **Ground-truth free evaluation**: Use [Databricks Agent Evaluation](<../eval_monitor.md>) judges to assess quality without labels.

The key is having **some** automated way to measure changes - perfect data isn't required. Focus on **relative improvements** as you test different strategies, not absolute scores. Even a small synthetic dataset can tell you if reranking improves quality by 15% or if hybrid search helps your specific use case.

### Choose quality metrics

Choose your quality metrics based on your use case:

**If recall matters most** (need all relevant information):

- **RAG agents**: Missing key context leads to incorrect answers or hallucinations.
- **Pharma clinical trial matching**: Cannot miss eligible patients or relevant studies.
- **Financial compliance search**: Need all relevant regulations, risk factors, or precedents.
- **Manufacturing root cause analysis**: Must surface all related incidents and failure patterns.
- **Metric to track**: Recall@k (for example, recall@10, recall@50).

**If precision matters most** (need only the most relevant results):

- **Entity resolution/fuzzy matching**: Matching customer records, supplier names, or product SKUs across systems.
- **Financial services deduplication**: Identifying duplicate transactions or accounts with high confidence.
- **Supply chain part matching**: Finding exact or compatible components across catalogs.
- **Tech support knowledge base**: Engineers need the exact solution in top results.
- **Metric to track**: Precision@k (for example, precision@3, precision@10).

**Balanced use cases** (need both good recall and precision):

- **M&A due diligence**: Can't miss risks (recall) but need relevant docs first (precision).
- **Patent prior art search**: Comprehensive coverage with most relevant patents prioritized.
- **Customer 360 matching**: Unifying customer data across multiple systems.

## Step 1: Enable hybrid search

Combine keyword precision with semantic understanding.

**When to use**:

- Users search with specific terms (product codes, technical terms).
- Need exact match for certain queries.
- Want fallback when semantic search misses obvious keyword matches.

**Impact on metrics**:

- Improves **recall** by catching both semantic and keyword matches.
- Improves **precision** for queries with specific terms.

**Implementation**: One-line change in AI Search.

```python
# Enable hybrid search
results = index.similarity_search(
    query_text="error code E404",
    query_type="HYBRID"  # Combines vector and keyword search
)
```

For more information, see [Query an AI Search index](<../query_ai_search/_index.md>).
