---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates)

<!-- explainer:start -->
> **From Microsoft Learn** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pipeline update starts a cluster, validates your source code, and refreshes the tables and views defined in the pipeline. You can trigger an update manually, on a schedule, or programmatically.

## Sections (read in order)

1. [What is a pipeline update?](<01_What_is_a_pipeline_update.md>)
2. [Pipeline refresh semantics](<02_Pipeline_refresh_semantics.md>)
3. [Start a pipeline update for failed tables](<03_Start_a_pipeline_update_for_failed.md>)
4. [Start a pipeline update to clear selective streaming flows' checkpoints](<04_Start_a_pipeline_update_to_clear_s.md>)
5. [Check a pipeline for errors without waiting for tables to update](<05_Check_a_pipeline_for_errors_withou.md>)
6. [Update result availability](<06_Update_result_availability.md>)
7. [Update run behavior](<07_Update_run_behavior.md>)
