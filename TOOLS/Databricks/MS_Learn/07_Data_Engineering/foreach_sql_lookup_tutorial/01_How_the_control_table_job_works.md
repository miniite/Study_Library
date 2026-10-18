---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_sql_lookup_tutorial/01_How_the_control_table_job_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a control table to drive a For each job - How the control-table job works

[← overview](<_index.md>) · [Step 1: Create the control table →](<02_Step_1_Create_the_control_table.md>) · section 1/6 of [Use a control table to drive a For each job](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Scale data ingestion across hundreds of sources using a metadata-driven control table with SQL and For each tasks in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The job wires three tasks together in sequence:

| Task | Type | What it does |
| --- | --- | --- |
| `read_segments` | SQL | Reads the control table and captures the rows as a JSON array |
| `process_segments` | For each | Iterates over the row array, launching the nested task one time per row |
| `run_segment_analysis` | Notebook or SQL (nested inside `For each`) | Runs one time per row, using that row's values to analyze one property segment |

The flow is `read_segments` → `process_segments` → `run_segment_analysis` (one time per row). The SQL task's output, a JSON array of row objects, flows into the `For each` task's **Inputs** field through the dynamic value reference `{{tasks.read_segments.output.rows}}`. The `For each` task then passes each row's fields to the nested task as parameters, available as `{{input.property_type}}` and `{{input.min_price}}`.

## Prerequisites

- A Azure Databricks workspace with permission to create jobs and notebooks.
- Permission to create tables in Unity Catalog, and permission to [create a schema in a catalog](<../../06_Data_guides/create_schema.md>) (the `USE CATALOG` and `CREATE SCHEMA` privileges) to hold the control table.
- A SQL warehouse to run the SQL tasks. If you do not have one, see [Create a SQL warehouse](<../../18_Compute/create/_index.md>).
- The `samples` catalog, which is available in every Unity Catalog-enabled workspace. The tutorial reads from `samples.wanderbricks.properties`, so there is no source data to set up.
