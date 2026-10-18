---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/intelligent_document_processing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/intelligent-document-processing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent document processing

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/intelligent-document-processing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks AI Functions to turn unstructured documents into structured insights with composable, governed pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/intelligent-document-processing](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/intelligent-document-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Intelligent Document Processing (IDP) converts unstructured content—such as PDFs, DOCX files, images, and presentations—into structured, enriched data that powers downstream agents, applications, and analytics.

Azure Databricks gives you three ways to run IDP, all built on the same research-developed AI Functions:

- **Agent Bricks UI**: A no-code, visual experience for parsing, extracting, and classifying documents. Use it to test sample documents, refine a schema or labels, and visually validate results before you scale.
- **SQL AI Functions**: Run intelligent document processing functions directly on the Lakehouse. Use them to process documents at scale, compose stages together, and build governed, production-grade pipelines in Lakeflow pipelines.
- **REST APIs**: Call the same AI Functions from applications, services, and automation workflows.

## Intelligent document processing capabilities

| **Capability** | **Agent Bricks UI** | **SQL function** | **REST API** |
| --- | --- | --- | --- |
| Convert PDFs, DOCX, images, and PPTs into structured text, tables, and figure descriptions. | [Document Parsing](<document_parsing.md>) | [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) | [AI Parse Document](https://docs.databricks.com/api/ai-functions/v1/ai-parse-document) |
| Pull structured fields from documents or plain text using a schema you define. | [Information Extraction](<info_extraction/_index.md>) | [`ai_extract`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract) | [AI Extract](https://docs.databricks.com/api/ai-functions/v1/ai-extract) |
| Assign predefined categories to documents or text, supporting up to 500+ labels. | [Classification](<classification.md>) | [`ai_classify`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify) | [AI Classify](https://docs.databricks.com/api/ai-functions/v1/ai-classify) |
| Transform parsed documents into semantic chunks ready for retrieval-augmented generation (RAG) and AI Search indexing. |  | [`ai_prep_search`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_prep_search) (Beta) |  |

## Common use cases

IDP on Azure Databricks powers a wide range of downstream applications:

- **Retrieval-augmented generation (RAG)**: Parse and structure documents to improve chunking, retrieval quality, and grounding for LLM applications.
- **Knowledge extraction and analytics**: Extract key fields and metadata to enable search, reporting, and business intelligence on document data.
- **Agent-driven workflows**: Route, classify, and enrich documents to support automated decision-making and task execution.
- **Document understanding and classification**: Organize large document corpora by type, topic, or content for downstream processing.

## How it works

Azure Databricks enables intelligent document processing as a unified, end-to-end workflow on the Lakehouse. Ingestion, parsing, enrichment, and downstream analysis are built on a single platform, so each stage works seamlessly together without requiring complex integration or data movement.

1. **Ingest and orchestrate**

   Use Lakeflow pipelines to ingest raw documents (such as PDFs, images, and DOCX files) and orchestrate your pipelines. Because ingestion and orchestration are natively integrated with the Lakehouse, documents flow directly into downstream processing without additional infrastructure.
2. **Parse documents (Bronze layer)**

   Apply [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) to convert raw files into structured representations. This creates a standardized bronze layer that captures text, tables/image descriptions, and document structure, forming a consistent foundation for all downstream use cases.
3. **Extract and classify**

   Use [`ai_extract`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract) and [`ai_classify`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify) to enrich parsed documents with structured fields and metadata. These functions operate directly on the parsed outputs, enabling you to extract key information, classify documents, and route them through workflows without additional transformation steps.
4. **Prepare for retrieval (RAG)**

   Apply [`ai_prep_search`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_prep_search) (Beta) to transform parsed documents into semantic chunks enriched with document-level context such as titles, section headers, and page references. The output is formatted for AI Search indexing, providing a consistent foundation for RAG and retrieval workloads.
5. **Analyze and operationalize**

   Leverage additional AI Functions or other tools (AI/BI dashboards, Apps, AI Search) for downstream analytics, retrieval (RAG), and agent-driven workflows. Because all data remains on the Lakehouse, structured document data can be immediately used for search, dashboards, and applications.
