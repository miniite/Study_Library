---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_data_pipeline_rag"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build an unstructured data pipeline for RAG

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to build an unstructured data pipeline for AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to build an unstructured data pipeline for AI applications. Unstructured pipelines are particularly useful for Retrieval-Augmented Generation (RAG) applications.

Learn how to convert unstructured content like text files and PDFs into a vector index that agents or other retrievers can query. You also learn how to experiment and tune your pipeline to optimize chunking, indexing, and parsing data, allowing you to troubleshoot and experiment with the pipeline to achieve better results.

## Sections (read in order)

1. [Unstructured data pipeline notebook + Key components of the data pipeline](<01_Unstructured_data_pipeline_noteboo.md>)
2. [Corpus composition and ingestion](<02_Corpus_composition_and_ingestion.md>)
3. [Data preprocessing](<03_Data_preprocessing.md>)
4. [Chunking](<04_Chunking.md>)
5. [Embedding](<05_Embedding.md>)
