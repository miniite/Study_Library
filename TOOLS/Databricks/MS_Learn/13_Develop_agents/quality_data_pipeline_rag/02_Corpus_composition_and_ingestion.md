---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_data_pipeline_rag/02_Corpus_composition_and_ingestion"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build an unstructured data pipeline for RAG - Corpus composition and ingestion

[← Unstructured data pipeline notebook + Key components of the data pipeline](<01_Unstructured_data_pipeline_noteboo.md>) · [Data preprocessing →](<03_Data_preprocessing.md>) · section 2/5 of [Build an unstructured data pipeline for RAG](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to build an unstructured data pipeline for AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your RAG application can't retrieve the information required to answer a user query without the right data corpus. The correct data depends entirely on your application's specific requirements and goals, making it crucial to dedicate time to understanding the nuances of the available data. For more information, see [Agent development lifecycle](<../concepts/_index.md>).

For example, when building a customer support bot, you might consider including the following:

- Knowledge base documents
- Frequently Asked Questions (FAQs)
- Product manuals and specifications
- Troubleshooting guides

Engage domain experts and stakeholders from the beginning of any project to help identify and curate relevant content that could improve the quality and coverage of your data corpus. They can provide insights into the types of queries that users are likely to submit and help prioritize the most critical information to include.

Databricks recommends you ingest data in a scalable and incremental manner. Azure Databricks offers various methods for data ingestion, including fully managed connectors for SaaS applications and API integrations. As a best practice, raw source data should be ingested and stored in a target table. This approach ensures data preservation, traceability, and auditing. See [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).
