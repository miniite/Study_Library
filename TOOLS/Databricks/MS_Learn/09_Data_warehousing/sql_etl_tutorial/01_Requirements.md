---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL - Requirements

[← overview](<_index.md>) · [Step 2: Create a source table and load data →](<02_Step_2_Create_a_source_table_and_l.md>) · section 1/8 of [ETL in Databricks SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must meet the following requirements:

- A Azure Databricks workspace with [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) enabled.
- A [SQL warehouse](<../../18_Compute/sql_warehouse.md>) (serverless or pro).
- Have permission to [create a compute resource](<../../18_Compute/use_compute.md>) or [access to a compute resource](<../../18_Compute/use_compute.md#permissions>).
- [Serverless compute](<../../18_Compute/serverless.md>) enabled for your account. See [Features with limited regional availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).

## Step 1: Set up your catalog and schema

Open the [Databricks SQL editor](<../sql_editor.md>) and set your working catalog and schema. You must have permission to `USE` the catalog and schema you select:

```sql
USE CATALOG <your-catalog>;
USE SCHEMA <your-schema>;
```
