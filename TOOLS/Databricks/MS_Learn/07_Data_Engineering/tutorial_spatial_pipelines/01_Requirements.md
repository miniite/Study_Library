---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Requirements

[← overview](<_index.md>) · [Step 1: Create a pipeline →](<02_Step_1_Create_a_pipeline.md>) · section 1/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must meet the following requirements:

- Be logged in to a Azure Databricks workspace.
- Have [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) enabled for your workspace.
- Have [serverless compute](<../../18_Compute/serverless.md>) available in your workspace if you want to use Serverless Lakeflow pipelines (enabled by default in workspaces with Unity Catalog). If serverless compute is not available, the steps work with the default compute for your workspace.
- Have permission to [create a compute resource](<../../18_Compute/use_compute.md>) or access to a compute resource.
- Have permissions to [create a new schema in a catalog](<../../06_Data_guides/create_schema.md>). The required permissions are `USE CATALOG` and `CREATE SCHEMA`.
- Have permissions to [create a new volume in an existing schema](<../../06_Data_guides/utility_commands.md>). The required permissions are `USE SCHEMA` and `CREATE VOLUME`.
- Use a runtime that supports [native spatial types](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) and [spatial functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-st-geospatial-functions).
- For the full set of privileges required to create, run, refresh, and view pipelines and their output, see [Manage identities, permissions, and privileges for pipelines](<../privileges.md>).
