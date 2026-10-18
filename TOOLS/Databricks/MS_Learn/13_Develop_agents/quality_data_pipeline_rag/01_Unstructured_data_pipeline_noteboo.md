---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_data_pipeline_rag/01_Unstructured_data_pipeline_noteboo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build an unstructured data pipeline for RAG - Unstructured data pipeline notebook + Key components of the data pipeline

[← overview](<_index.md>) · [Corpus composition and ingestion →](<02_Corpus_composition_and_ingestion.md>) · section 1/5 of [Build an unstructured data pipeline for RAG](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to build an unstructured data pipeline for AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Unstructured data pipeline notebook

The following notebook shows you how to implement the information in this article to create an unstructured data pipeline.

#### Databricks unstructured data pipeline

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/unstructured-data-pipeline.html)

The foundation of any RAG application with unstructured data is the data pipeline. This pipeline is responsible for curating and preparing the unstructured data in a format the RAG application can use effectively.



While this data pipeline can become complex depending on the use case, the following are the key components you need to think about when first building your RAG application:

1. [Corpus composition and ingestion](#ingestion): Select the right data sources and content based on the specific use case.
2. [Data preprocessing](#data-preprocessing): Transform raw data into a clean, consistent format suitable for embedding and retrieval.
   1. [Parsing](#parsing): Extract relevant information from the raw data using appropriate parsing techniques.
   2. [Enrichment](#enrichment): Enrich data with additional metadata and remove noise.
      1. [Metadata extraction](#metadata-extraction): Extract helpful metadata to implement faster and more efficient data retrieval.
      2. [Deduplication](#deduplication): Analyze the documents to identify and eliminate duplicates or near-duplicate documents.
      3. [Filtering](#filtering): Eliminate irrelevant or unwanted documents from the collection.
3. [Chunking](#chunking): Break down the parsed data into smaller, manageable chunks for efficient retrieval.
4. [Embedding](#embedding): Convert the chunked text data into a numerical vector representation that captures its semantic meaning.
5. [Indexing and storage](#indexing): Create efficient vector indices for optimized search performance.
