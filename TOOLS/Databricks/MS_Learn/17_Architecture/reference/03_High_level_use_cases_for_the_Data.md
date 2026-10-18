---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/reference/03_High_level_use_cases_for_the_Data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks reference architectures (download) - High-level use cases for the Data + AI Platform on Azure

[← Common capabilities for all workloads](<02_Common_capabilities_for_all_worklo.md>) · [overview ↑](<_index.md>) · section 3/3 of [Databricks reference architectures (download)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Downloadable Databricks reference architectures (11x17 PDFs) showing data sources, ingestion, transformation, processing, serving, analytics, and storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Built-in ingestion from SaaS apps and databases with Lakeflow Connect

![Ingestion with LFC on Azure Databricks.](<../../_media/azure_ref_arch_lakeflow_a3f930_bc0ab5.png>)

**[Download: Lakeflow Connect reference architecture for Azure Databricks.](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-lakeflow-for-azure.pdf)**

Databricks [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/) offers built-in connectors for ingestion from enterprise applications and databases. The resulting ingestion pipeline is governed by Unity Catalog and is powered by serverless compute and [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>).

Lakeflow Connect leverages efficient incremental reads and writes to make data ingestion faster, scalable, and more cost-efficient, while your data remains fresh for downstream consumption.

### Batch ingestion and ETL

![Reference architecture for batch ETL on Azure Databricks.](<../../_media/azure_ref_arch_batch_28a379_81f735.png>)

**[Download: Batch ETL reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-batch-for-azure.pdf)**

Ingestion tools use source-specific adapters to read data from the source and then either store it in the cloud storage from where Auto Loader can read it, or call Databricks directly (for example, with partner ingestion tools integrated into the Databricks platform). To load the data, the Databricks ETL and processing engine runs the queries via [Pipelines](<../../07_Data_Engineering/ldp.md>). Orchestrate single or multitask jobs using [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) and govern them using Unity Catalog (access control, audit, lineage, and so on). To provide access to specific golden tables for low-latency operational systems, export the tables to an operational database such as an RDBMS or key-value store at the end of the ETL pipeline.

### Streaming and change data capture (CDC)

![Spark structured streaming architecture on Azure Databricks.](<../../_media/azure_ref_arch_streaming_cdc_04d278_161f90.png>)

**[Download: Spark structured streaming architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-streaming-cdc-for-azure.pdf)**

The Databricks ETL engine uses [Spark Structured Streaming](<../../22_Apache_Spark/concepts.md>) to read from event queues such as Apache Kafka or Azure Event Hub. The downstream steps follow the approach of the Batch use case above.

Real-time [change data capture](<../../07_Data_Engineering/what_is_cdc/_index.md>) (CDC) typically stores the extracted events in an event queue. From there, the use case follows the streaming use case.

If CDC is done in batch, with the extracted records stored in cloud storage first, Databricks Auto Loader can read them, and the use case follows Batch ETL.

### Machine learning and AI (traditional)

![Machine learning and AI reference architecture for Azure Databricks.](<../../_media/azure_ref_arch_ai_aecfbc_dbefaf.png>)

**[Download: Machine learning and AI reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-ai-for-azure.pdf)**

For machine learning, the Databricks Data + AI Platform provides state-of-the-art [machine and deep learning libraries](<../../15_Machine_learning/databricks_runtime_ml.md#libraries-included-in-databricks-runtime-ml>). It provides capabilities such as [Feature Store](<../../15_Machine_learning/feature_store/_index.md>) and [Model Registry](<../../15_Machine_learning/manage_model_lifecycle/_index.md>) (both integrated into Unity Catalog), low-code features with [AutoML](<../../15_Machine_learning/automl.md>), and MLflow integration into the data science lifecycle.

Unity Catalog governs all data science-related assets (tables, features, and models), and data scientists can use [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) to orchestrate their jobs.

For deploying models in a scalable and enterprise-grade way, use the [MLOps](<../../15_Machine_learning/mlops_workflow/_index.md>) capabilities to publish the models in model serving.

### Agent applications

![AI application reference architecture for Azure Databricks.](<../../_media/azure_ref_arch_ai_agent_f6a42b_42b52a.png>)

**[Download: AI application reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-gen-ai-agent-for-azure.pdf)**

For deploying models in a scalable and enterprise-grade way, use the MLOps capabilities to publish the models in model serving.

### BI and SQL analytics

![BI and SQL analytics reference architecture for Azure Databricks.](<../../_media/azure_ref_arch_bi_eb5420_4a27f8.png>)

**[Download: BI and SQL analytics reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-bi-for-azure.pdf)**

For BI use cases, business analysts can use [dashboards](<../../16_Business_intelligence/dashboards.md>), the [Databricks SQL editor](<../../09_Data_warehousing/sql_editor.md>) or [BI tools](<../../16_Business_intelligence/tools.md>) such as Tableau or Power BI. In all cases, the engine is Databricks SQL (serverless or non-serverless), and Unity Catalog provides data discovery, exploration, and access control.

### Business Apps

![Business Apps for Databricks for Azure Databricks.](<../../_media/azure_ref_arch_apps_246051_a09129.png>)

**[Download: Business Apps for Databricks for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-apps-for-azure.pdf)**

[Databricks Apps](<../../19_Apps/databricks_apps.md>) enables developers to build and deploy secure data and AI applications directly on the Databricks platform, which eliminates the need for separate infrastructure. Apps are hosted on the Databricks serverless platform and integrate with key platform services. Use [Lakebase](<../../08_Lakebase_Postgres/instances.md>) if the app needs OLTP data that was synced from Databricks.

### Lakehouse federation

![Lakehouse federation reference architecture for Azure Databricks.](<../../_media/azure_ref_arch_lh_federation_546fd8_77c89d.png>)

**[Download: Lakehouse federation reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-lh-federation-for-azure.pdf)**

[Lakehouse Federation](<../../06_Data_guides/query_federation.md>) allows external data SQL databases (such as MySQL, Postgres, SQL Server, or Azure Synapse) to be integrated with Databricks.

All workloads (AI, DWH, and BI) can benefit from this without the need to ETL the data into object storage first. The external source catalog is mapped into the Unity catalog and fine-grained access control can be applied to access via the Databricks platform.

### Catalog federation

![Catalog federation reference architecture for Azure Databricks.](<../../_media/azure_ref_arch_cat_federation_312d01_f2d192.png>)

**[Download: Catalog federation reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-cat-federation-for-azure.pdf)**

[Catalog federation](<../../06_Data_guides/hms_federation_concepts/_index.md>) allows external Hive Metastores (such as MySQL, Postgres, SQL Server, or Azure Synapse) to be integrated with Databricks.

All workloads (AI, DWH, and BI) can benefit from this without the need to ETL the data into object storage first. The external source catalog is added to Unity Catalog where fine-grained access control is applied via the Databricks platform.

### Share Data with 3rd party tools

![Enterprise data sharing reference architecture for Azure Databricks.](<../../_media/azure_ref_arch_3p_sharing_6bf710_8ba6d1.png>)

**[Download: Share data with 3rd-party tools reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-3p-sharing-for-azure.pdf)**

Enterprise-grade data sharing with 3rd parties is provided by [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>). It enables direct access to data in the object store secured by Unity Catalog. This capability is also used in the [Databricks Marketplace](<../../10_Data_sharing/marketplace.md>), an open forum for exchanging data products.

### Consume shared data from Databricks

![Consume shared data from Databricks for Azure Databricks.](<../../_media/azure_ref_arch_d2d_sharing_2fd1b3_b6044d.png>)

**[Download: Consume shared data from Databricks reference architecture for Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-use-case-d2d-sharing-for-azure.pdf)**

The [OpenSharing Databricks-to-Databricks protocol](<../../10_Data_sharing/share_data_databricks.md>) allows users to share data securely with any Databricks user, regardless of account or cloud host, as long as that user has access to a workspace enabled for Unity Catalog.
