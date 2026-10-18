---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Requirements

[← overview](<_index.md>) · [Change data capture in an ETL pipeline →](<02_Change_data_capture_in_an_ETL_pipe.md>) · section 1/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must meet the following requirements:

- [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) is enabled for your workspace.
- [Serverless compute](<../../18_Compute/serverless.md>) is available in your workspace (enabled by default in workspaces with Unity Catalog). Serverless Lakeflow pipelines are not available in all workspace regions. See [Features with limited regional availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support) for available regions. If serverless compute is not available, the steps should work with the default compute for your workspace.
- Permission to [create a compute resource](<../../18_Compute/use_compute.md>) or [access to a compute resource](<../../18_Compute/use_compute.md#permissions>).
- Permissions to [create a new schema in a catalog](<../../06_Data_guides/create_schema.md>). The required permissions are `USE CATALOG` and `CREATE SCHEMA`.
- Permissions to [create a new volume in an existing schema](<../../06_Data_guides/utility_commands.md>). The required permissions are `USE SCHEMA` and `CREATE VOLUME`.
- For the full set of privileges required to create, run, refresh, and view pipelines and their output, see [Manage identities, permissions, and privileges for pipelines](<../privileges.md>).
