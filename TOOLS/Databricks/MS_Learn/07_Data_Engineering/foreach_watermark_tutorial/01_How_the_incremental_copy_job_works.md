---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial/01_How_the_incremental_copy_job_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task - How the incremental copy job works

[← overview](<_index.md>) · [Step 1: Create the watermark control table →](<02_Step_1_Create_the_watermark_contro.md>) · section 1/7 of [Copy multiple tables incrementally with a For each task](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The job uses three task types wired together in sequence:

| Task | Type | What it does |
| --- | --- | --- |
| `read_watermarks` | SQL | Reads the watermark control table and returns one row per source table |
| `copy_tables` | For each | Iterates over `{{tasks.read_watermarks.output.rows}}`, running the nested task once per source table |
| `copy_incremental` (nested) | Notebook | Reads rows added since the last watermark, writes them to the target table, and advances the watermark |

The SQL task output (a JSON array of row objects) flows into the `For each` task's **Inputs** field using `{{tasks.read_watermarks.output.rows}}`. The nested notebook receives `source_table`, `target_table`, `watermark_column`, and `last_watermark` for each iteration.

## Prerequisites

- A Azure Databricks workspace with permission to create jobs and notebooks
- Permission to create schemas and tables in Unity Catalog
- A SQL warehouse to run SQL tasks

This tutorial reads from the `samples.wanderbricks` sample dataset and writes to a schema named by the `catalog` and `schema` variables at the top of each code block. Those variables default to `main.example_output`. To write somewhere else, change both values consistently across every block. The example creates the schema if it doesn't exist.
