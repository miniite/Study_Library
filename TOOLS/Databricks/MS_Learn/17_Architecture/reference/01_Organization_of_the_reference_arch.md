---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/reference/01_Organization_of_the_reference_arch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks reference architectures (download) - Organization of the reference architectures

[← overview](<_index.md>) · [Common capabilities for all workloads →](<02_Common_capabilities_for_all_worklo.md>) · section 1/3 of [Databricks reference architectures (download)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Downloadable Databricks reference architectures (11x17 PDFs) showing data sources, ingestion, transformation, processing, serving, analytics, and storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The reference architecture is structured along the swim lanes *Source*, *Ingest*, *Transform*, *Query/Process*, *Serve*, *Analysis*, and *Storage*:

- **Source**

  There are three ways to integrate external data into the Data + AI Platform:

  - [ETL](<../../04_Get_started_tutorials/etl_quick_start.md>): The platform enables integration with systems that provide semi-structured and unstructured data (such as sensors, IoT devices, media, files, and logs), as well as structured data from relational databases or business applications.
  - [Lakehouse Federation](<../../06_Data_guides/query_federation.md>): SQL sources, such as relational databases, can be integrated into Databricks and [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) without ETL. In this case, the source system data is governed by Unity Catalog, and queries are pushed down to the source system.
  - Catalog Federation: Hive Metastore catalogs can also be integrated into Unity Catalog through [catalog federation](<../../06_Data_guides/hms_federation_concepts/_index.md>), allowing Unity Catalog to control the tables stored in Hive Metastore.
- **Ingest**

  Ingest data into Databricks via batch or streaming:

  - [Databricks Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/) offers built-in connectors for ingestion from enterprise applications and databases. The resulting ingestion pipeline is governed by Unity Catalog and is powered by serverless compute and [Pipelines](<../../07_Data_Engineering/ldp.md>).
  - Files delivered to cloud storage can be loaded directly using the Databricks [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).
  - For batch ingestion of data from enterprise applications into [Delta Lake](<../../21_Tables/delta/_index.md>), the [Databricks platform](<../../02_What_is_Databricks/lakehouse.md>) relies on [partner ingest tools](<../../24_Technology_partners/ingestion.md>) with specific adapters for these systems of record.
  - Streaming events can be ingested directly from event streaming systems such as Kafka using Databricks [Structured Streaming](<../../22_Apache_Spark/concepts.md>). Streaming sources can be sensors, IoT, or [change data capture](<../../07_Data_Engineering/cdc/_index.md>) processes.
- **Storage**

  - Data is typically stored in the cloud storage system where the ETL pipelines use the [medallion architecture](<../medallion/_index.md>) to store data in a curated way as [Delta files/tables](<../../21_Tables/delta/_index.md>) or [Apache Iceberg tables](<../../21_Tables/iceberg_reads/_index.md>).
- **Transform** and **Query / process**

  - The Databricks platform uses its engines [Apache Spark](<../../22_Apache_Spark/spark.md>) and [Photon](<../../18_Compute/photon.md>) for all transformations and queries.
  - [Pipelines](<../../07_Data_Engineering/ldp.md>) is a declarative framework for simplifying and optimizing reliable, maintainable, and testable data processing pipelines.
  - Powered by Apache Spark and Photon, the Databricks Data + AI Platform supports both types of workloads: SQL queries via [SQL warehouses](<../../18_Compute/sql_warehouse.md>), and SQL, Python and Scala workloads via workspace [clusters](<../../18_Compute/compute.md>).
  - For data science (ML Modeling and [AI](<../../15_Machine_learning/machine_learning.md>)), the Databricks [AI and Machine Learning platform](<../../15_Machine_learning/machine_learning.md>) provides specialized ML runtimes for [AutoML](<../../15_Machine_learning/automl.md>) and for coding ML jobs. All data science and [MLOps workflows](<../../15_Machine_learning/mlops_workflow/_index.md>) are best supported by [MLflow](<../../15_Machine_learning/mlflow/_index.md>).
- **Serving**

  - For data warehousing (DWH) and BI use cases, the Databricks platform provides [Databricks SQL](<../../09_Data_warehousing/sql.md>), the data warehouse powered by [SQL warehouses](<../../18_Compute/create/_index.md>), and [serverless SQL warehouses](<../../25_Administration/serverless.md>).
  - For machine learning, [Model Serving](<../../15_Machine_learning/model_serving/_index.md>) is a scalable, real-time, enterprise-grade model serving capability hosted in the Databricks control plane. [Unity Gateway](<../../28_AI_governance/ai_gateway.md>) is Databricks' solution for governing and monitoring access to supported AI models and their associated model serving endpoints.
  - Operational databases:

    - [Lakebase](<../../08_Lakebase_Postgres/instances.md>) is an online transaction processing (OLTP) database based on Postgres and fully integrated with the Databricks Data + AI Platform. It allows you to create OLTP databases on Databricks and integrate OLTP workloads with Databricks.
    - [External systems](<../../06_Data_guides/query_federation.md>), such as operational databases, can be used to store and deliver final data products to user applications.
- **Collaboration**:

  - Business partners get secure access to the data they need through [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>).
  - Based on OpenSharing, the [Databricks Marketplace](<../../10_Data_sharing/marketplace.md>) is an open forum for exchanging data products.
  - [Clean Rooms](<../../10_Data_sharing/clean_rooms/_index.md>) are secure and privacy-protecting environments where multiple users can work together on sensitive enterprise data without direct access to each other's data.
- **Analysis**

  - The final business applications are in this swim lane. Examples include custom clients such as AI applications connected to [Model Serving](<../../15_Machine_learning/model_serving/_index.md>) for real-time inference or applications that access data pushed from Databricks to an operational database.
  - For BI use cases, analysts typically use [BI tools to access the data warehouse](<../../24_Technology_partners/bi.md>). SQL developers can additionally use the [Databricks SQL Editor](<../../09_Data_warehousing/sql_editor.md>) (not shown in the diagram) for queries and dashboarding.
  - The Data + AI Platform also offers [dashboards](<../../16_Business_intelligence/dashboards.md>) to build data visualizations and share insights.
- **Integrate**

  - The Databricks platform integrates with standard identity providers for [user management](<../../25_Administration/users_groups/_index.md>) and [single sign on (SSO)](<../../26_Security_compliance/auth.md#sso>).
  - External AI services like [OpenAI](<../../15_Machine_learning/external_models_tutorial/_index.md>), [LangGraph](https://github.com/databricks/app-templates/tree/main/agent-langgraph) or [HuggingFace](<../../15_Machine_learning/huggingface.md>) can be used directly from within the Databricks Intelligence Platform.
  - External orchestrators can either use the comprehensive [REST API](#) or dedicated connectors to external orchestration tools like [Apache Airflow](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/connections/databricks.html).
  - Unity Catalog is used for all data & AI governance in the Databricks Intelligence Platform and can integrate other databases into its governance through [Lakehouse Federation](<../../06_Data_guides/query_federation.md>).

    Additionally, Unity Catalog can be integrated into other enterprise catalogs, e.g. [Purview](https://learn.microsoft.com/en-us/purview/register-scan-azure-databricks-unity-catalog). Contact the enterprise catalog vendor for details.
