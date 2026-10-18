---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/introduction/02_ETL_and_data_engineering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/introduction/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks? - ETL and data engineering

[← Managed open source integration](<01_Managed_open_source_integration.md>) · [Machine learning, AI, and data science →](<03_Machine_learning_AI_and_data_scien.md>) · section 2/6 of [What is Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn what the Azure Databricks Data + AI Platform is.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/introduction/](https://learn.microsoft.com/en-us/azure/databricks/introduction/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Whether you're generating dashboards or powering artificial intelligence applications, data engineering provides the backbone for data-centric companies by making sure data is available, clean, and stored in data models for efficient discovery and use. Azure Databricks combines the power of [Apache Spark](<../../22_Apache_Spark/spark.md>) with [Delta](<../../21_Tables/delta/_index.md>) and custom tools to provide an unrivaled ETL experience. Use SQL, Python, and Scala to compose ETL logic and orchestrate scheduled job deployment with a few clicks.

[Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) further simplify ETL by intelligently managing dependencies between datasets and automatically deploying and scaling production infrastructure to ensure timely and accurate data delivery to your specifications.

Azure Databricks provides tools for [data ingestion](https://learn.microsoft.com/en-us/azure/databricks/ingestion/), including [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/), an efficient and scalable tool for incrementally and idempotently loading data from cloud object storage and data lakes into the data lakehouse.
