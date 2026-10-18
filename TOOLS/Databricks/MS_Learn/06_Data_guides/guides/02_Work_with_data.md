---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/guides/02_Work_with_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/guides/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data guides - Work with data

[← Find and access data](<01_Find_and_access_data.md>) · [Configure data access →](<03_Configure_data_access.md>) · section 2/5 of [Data guides](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to find, access, and work with data on the Databricks Data + AI Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/guides/](https://learn.microsoft.com/en-us/azure/databricks/guides/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides an overview of common data tasks and the tools used to perform those tasks.

For all of the tasks described, users must have proper permissions to tools, compute resources, data, and other workspace artifacts. See [Configure data access](#admin-access) and [Configure workspaces and infrastructure](#admin-infra).

| Feature area | Resources |
| --- | --- |
| Database objects | In addition to tables and views, Azure Databricks uses other securable database objects such as volumes to securely govern data. See [Database objects in Azure Databricks](<../database_objects.md>). |
| Data permissions | Unity Catalog governs all read and write operations in enabled workspaces. You must have adequate permissions to complete these operations. See [Securable objects in Unity Catalog](<../../27_Unity_Catalog/privileges_reference/_index.md>). |
| ETL | Extract, transform, and load (ETL) workloads are among the most common uses for Apache Spark and Azure Databricks, and most of the platform has features built and optimized for ETL. See [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<../../04_Get_started_tutorials/data_pipeline_get_started/_index.md>). |
| Queries | - All transformations, reports, analyses, or model training runs begin with a query against a table, view, or data files. You can query data using either batch or stream processing. See [Query data](<../query/_index.md>). - Perform ad hoc queries using the SQL query editor or notebooks to query tables, views, and other data assets. See [Databricks SQL editor](<../../09_Data_warehousing/sql_editor.md>) and [Databricks notebooks](<../../20_Notebooks/notebooks.md>). |
| Dashboards & insights | - AI/BI dashboards allow you to extract and visualize insights easily in the UI. See [Dashboards](<../../16_Business_intelligence/dashboards.md>). - Genie Agents use text prompts to answer questions and provide insights informed by your data. See [Genie Agents](<../../11_Genie/genie_agents.md>). |
| Ingest | - Lakeflow Connect ingests data from popular external systems. See [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/). - Auto Loader can be used with Lakeflow pipelines or Structured Streaming jobs to incrementally ingest data from cloud object storage. See [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/). - You can use Lakeflow pipelines or Structured Streaming to ingest data from message queues including Kafka. See [Query streaming data](<../streaming.md>). |
| Transformations | Azure Databricks uses common syntax and tooling for transformations that range in complexity from SQL CTAS statements to near real-time streaming applications.   - To learn about using SQL queries for DDL and DML, see [Access and manage saved queries](<../../09_Data_warehousing/queries.md>). - For an overview of PySpark, see [PySpark on Azure Databricks](<../../22_Apache_Spark/pyspark.md>). - For details on Structured Streaming, see [Structured Streaming concepts](<../../22_Apache_Spark/concepts.md>). |
| AI and machine learning | The Databricks Data + AI Platform provides a suite of tools for data science, machine learning, and AI applications. See [Machine learning on Azure Databricks](<../../15_Machine_learning/machine_learning.md>). |
