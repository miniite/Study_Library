---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/scope/03_The_scope_of_the_Databricks_Platfo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The scope of the Databricks platform - The scope of the Databricks Platform

[← Domains of the platform framework](<02_Domains_of_the_platform_framework.md>) · [overview ↑](<_index.md>) · section 3/3 of [The scope of the Databricks platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - The scope of the Azure Databricks platform: the data team personas it serves and the layers spanning ETL, analytics, AI, and data warehousing on the lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/scope); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks Data + AI Platform and its components can be mapped to the framework in the following way:



**[Download: Scope of Databricks - Databricks components](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/scope-of-the-data-intelligence-platform-azure.pdf)**

### Data workloads on Azure Databricks

Most importantly, the Databricks Data + AI Platform covers all relevant workloads for the data domain in one platform, with [Apache Spark](<../../22_Apache_Spark/spark.md>)/[Photon](<../../18_Compute/photon.md>) as the engine:

- **Ingest and transform**

  Databricks offers several ways of data ingestion:

  - [Databricks Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/) offers built-in connectors for ingestion from enterprise applications and databases. The resulting ingestion pipeline is governed by Unity Catalog and is powered by serverless compute and Lakeflow pipelines.
  - [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) incrementally and automatically processes files landing in cloud storage in scheduled or continuous jobs - without the need to manage state information. Once ingested, raw data needs to be transformed so it's ready for BI and ML/AI. Databricks provides powerful ETL capabilities for data engineers, data scientists, and analysts.

  [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) allow writing ETL jobs in a declarative way, simplifying the entire implementation process. Data quality can be improved by defining [data expectations](<../../07_Data_Engineering/expectations/_index.md>).
- **Advanced analytics, ML, and AI**

  The platform includes a set of fully integrated machine learning and AI tools for [traditional machine and deep learning](<../../15_Machine_learning/machine_learning.md#machine-learning-on-databricks>), as well as [AI and large language models (LLMs)](<../../13_Develop_agents/agents.md>). It covers the entire workflow from [preparing data](<../../15_Machine_learning/load_data.md>) to building [machine learning](<../../15_Machine_learning/train_model.md>) and [deep learning](<../../15_Machine_learning/deep_learning.md>) models, to [Model Serving](<../../15_Machine_learning/model_serving/_index.md>).

  [Spark Structured Streaming](<../../22_Apache_Spark/concepts.md>) and [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) enable real-time analytics.
- **Data warehouse**

  The Databricks Data + AI Platform also has a complete data warehouse solution with [Databricks SQL](<../../09_Data_warehousing/sql.md>), centrally governed by [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) with fine-grained access control.

  [AI functions](<../../13_Develop_agents/ai_functions/_index.md>) are built-in SQL functions that allow you to apply AI on your data directly from SQL. Integrating AI into analysis jobs provides access to information previously inaccessible to analysts, and empowers them to make more informed decisions, manage risks, and sustain a competitive advantage through data-driven innovation and efficiency.

- **Operational database**

  [Lakebase](<../../08_Lakebase_Postgres/instances.md>) is an online transaction processing (OLTP) database based on Postgres and fully integrated with the Databricks Data + AI Platform. It allows you to create an OLTP database on Databricks, and integrate OLTP workloads with your Lakehouse. Lakebase allows to sync data between OLTP and online analytical processing (OLAP) workloads, and is well integrated with [Feature management](<../../15_Machine_learning/feature_store/_index.md>), [SQL warehouses](<../../18_Compute/sql_warehouse.md>), and [Databricks Apps](<../../19_Apps/databricks_apps.md>).

### Outline of Azure Databricks feature areas

This is a mapping of the Databricks Data + AI Platform features to the other layers of the framework, from bottom to top:

- **Cloud storage**

  All data for the lakehouse is stored in the cloud provider's object storage. Databricks supports three cloud providers: AWS, Azure, and GCP. Files in various structured and semi-structured formats (for example, Parquet, CSV, JSON, and Avro), as well as unstructured formats (such as images and documents), are ingested and transformed using either batch or streaming processes.

  [Delta Lake](<../../21_Tables/delta/_index.md>) is the recommended data format for the lakehouse (file transactions, reliability, consistency, updates, and so on). It's also possible to [read Delta tables using Apache Iceberg clients](<../../21_Tables/iceberg_reads/_index.md>).

  No proprietary data formats are used in the Databricks Data + AI Platform: [Delta Lake](https://delta.io/) and [Iceberg](https://iceberg.apache.org/) are open source to avoid vendor lock-in.
- **Data and AI governance**

  On top of the storage layer, [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) offers a wide range of data and AI governance capabilities, including [metadata management](<../../27_Unity_Catalog/best_practices_4be761/_index.md>) in the metastore, [access control](<../../27_Unity_Catalog/manage_privileges/_index.md>), [auditing](<../../25_Administration/audit_logs_05dc40/_index.md>), [data discovery](<../../06_Data_guides/catalog_explorer.md>), and [data lineage](<../../27_Unity_Catalog/data_lineage/_index.md>).

  [Data quality monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>) provides out-of-the-box quality metrics for data and AI assets, and auto-generated dashboards to visualize these metrics.

  External SQL sources can be integrated into the lakehouse and Unity Catalog through [Lakehouse Federation](<../../06_Data_guides/query_federation.md>).
- **AI engine**

  The Data + AI Platform is built on the lakehouse architecture and enhanced by [Databricks AI-powered features](<../../11_Genie/databricks_ai.md>). Databricks AI combines AI with the unification benefits of the lakehouse architecture to understand the unique semantics of your data. Intelligent Search and the [Genie Code](<../../11_Genie/genie_code.md>) are examples of AI powered services that simplify working with the platform for every user.
- **Orchestration**

  [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) enable you to run diverse workloads for the full data and AI lifecycle on any cloud. They allow you to orchestrate jobs as well as Lakeflow pipelines for SQL, Spark, notebooks, DBT, ML models, and more.

  The platform also supports [CI/CD](<../../23_Developers/ci_cd_c51792/_index.md>) and [MLOps](<../../23_Developers/mlops_stacks/_index.md>)
- **ETL & DS tools**

  At the consumption layer, data engineers and ML engineers typically work with the platform using [IDEs](<../../23_Developers/dev_tools.md>). Data scientists often prefer [notebooks](<../../20_Notebooks/notebooks.md>) and use the ML & AI runtimes, and the machine learning workflow system [MLflow](<../../15_Machine_learning/mlflow/_index.md>) to track experiments and manage the model lifecycle.
- **BI tools**

  Business analysts typically use their preferred BI tool to access the Databricks data warehouse. Databricks SQL can be queried by different Analysis and BI tools, see [BI and visualization](<../../09_Data_warehousing/sql.md>)

  In addition, the platform offers query and analysis tools out of the box:

  - [AI/BI Dashboards](<../../16_Business_intelligence/dashboards.md>) to drag-and-drop data visualizations and share insights.
  - Domain experts, such as data analysts, configure [Genie Agents](<../../11_Genie/genie_agents.md>) with datasets, sample queries, and text guidelines to help Genie translate business questions into analytical queries. After set up, business users can ask questions and generate visualizations to understand operational data.
  - [SQL editor](<../../09_Data_warehousing/sql_editor.md>) for SQL analysts to analyze data.
- **Data and AI apps**

  [Databricks Apps](<../../19_Apps/databricks_apps.md>) lets developers create secure data and AI applications on the Databricks platform and share those apps with users.
- **Collaboration**

  [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) is an [open protocol](<../../10_Data_sharing/read_data_open/_index.md>) developed by Databricks for secure data sharing with other organizations regardless of the computing platforms they use.

  [Databricks Marketplace](<../../10_Data_sharing/marketplace.md>) is an open forum for exchanging data products. It takes advantage of OpenSharing to give data providers the tools to share data products securely and data consumers the power to explore and expand their access to the data and data services they need.

  [Clean Rooms](<../../10_Data_sharing/clean_rooms/_index.md>) use OpenSharing and serverless compute to provide a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
