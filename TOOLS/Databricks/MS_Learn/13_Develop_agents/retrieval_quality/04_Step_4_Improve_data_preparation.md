---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality/04_Step_4_Improve_data_preparation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search retrieval quality guide - Step 4: Improve data preparation

[← Step 3: Add reranking](<03_Step_3_Add_reranking.md>) · [Step 5: Query optimization →](<05_Step_5_Query_optimization.md>) · section 4/7 of [AI Search retrieval quality guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Improve Databricks AI Search retrieval quality for RAG, search, and matching using hybrid search, metadata filtering, reranking, and better data preparation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes some techniques you can use to improve data preparation: chunking, parsing, adding semantic context, and cleaning data.

### Chunking strategy

Chunk size optimization remains an active area of research. Recent work from DeepMind ([LIMIT](https://arxiv.org/abs/2508.21038)) shows embeddings can fail to capture basic information in long contexts, making this a nuanced decision.

**Starting points for experimentation**:

```python
# Common configurations to test
small_chunks = 256   # Better for precise fact retrieval
medium_chunks = 512  # Balanced approach
large_chunks = 1024  # More context per chunk
```

**Key trade-offs to consider**:

- **Smaller chunks**: Better localization of specific information, but may lose context.
- **Larger chunks**: More context preserved, but harder to pinpoint relevant information.
- **Context limits**: Must fit within LLM context window when retrieving multiple chunks.

**More impactful optimizations**: Instead of over-optimizing chunk size, focus on:

1. **Information extraction for metadata**: Extract entities, topics, and categories to enable precise filtering.
2. **High-quality parsing**: Use [ai\_parse\_document](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) for clean, structured text.
3. **Semantic metadata**: Add document summaries and section headers to chunks.

Also consider the following advanced approaches. These techniques require more effort but can have a bigger impact:

**Semantic chunking**: Group sentences by similarity rather than fixed size.

- Use embeddings to find natural semantic boundaries.
- Keeps related ideas together.
- Better context preservation.
- See [The ultimate guide to chunking strategies for RAG applications](https://community.databricks.com/t5/technical-blog/the-ultimate-guide-to-chunking-strategies-for-rag-applications/ba-p/113089).

**Parent-child chunking** (small-to-big retrieval):

```python
# Record child and parent chunks in your source table
for parent_chunk in create_chunks(doc, size=2048):  # Large for context
    for child_chunk in create_chunks(parent_chunk, size=512):  # Small for precision
        source_table.append({"text": child_chunk, "parent_text": parent_chunk})

# Search children, return parents
results = index.similarity_search(
    query_text="Is attention all you need?",
    num_results=10,
    columns=["text", "parent_text"]
)
```

See [LangChain parent document retriever docs](https://python.langchain.com/docs/how_to/parent_document_retriever/).

### Document parsing

For PDFs and complex documents, Databricks recommends using [ai\_parse\_document](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) for high-quality parsing. Poor parsing (missing tables, broken formatting) directly impacts retrieval quality.

### Enrich with semantic metadata

Add semantic context to improve retrieval.

**Why this works**:

- Provides additional semantic signal for embedding models.
- Gives rerankers more context for scoring.
- Helps with queries that reference document-level concepts.

**Option 1: Include metadata in chunks**

```python
# Prepend document summary to each chunk
chunk_with_context = f"""
Document: {doc_title}
Summary: {doc_summary}
Section: {section_name}
{chunk_content}
"""
```

**Option 2: Store as separate metadata columns**

```python
# Store semantic metadata for reranker to use
metadata = {
    "doc_summary": "Technical manual for brake system maintenance",
    "section": "Emergency brake adjustment procedures",
    "keywords": ["brake", "safety", "adjustment"]
}
```

Important

This approach requires downstream processing to leverage the metadata:

- For semantic metadata: Use reranking with `columns_to_rerank` parameter to consider these columns.
- For keyword-only metadata: Use hybrid search (full-text mode) to match against these fields.

### Data cleaning

- Remove boilerplate (headers, footers, page numbers).
- Preserve document structure (headings, lists, tables).
- Maintain semantic boundaries when chunking.
