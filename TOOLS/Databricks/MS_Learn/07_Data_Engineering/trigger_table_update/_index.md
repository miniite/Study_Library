---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/trigger_table_update"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when source tables are updated

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update)

<!-- explainer:start -->
> **From Microsoft Learn** - Trigger a Lakeflow Job run when source tables are updated, so jobs run when new data is ready without a continuously running cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update](https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use *table update triggers* to trigger a run of your job when source tables are updated. Use this feature to run a job when new data is ready without the need for a continuously running cluster or knowledge of the processes that update a table.

## Sections (read in order)

1. [How table update triggers work](<01_How_table_update_triggers_work.md>)
2. [Add a table update trigger](<02_Add_a_table_update_trigger.md>)
3. [Table update triggers with file events](<03_Table_update_triggers_with_file_ev.md>)
4. [Job parameters associated with table update triggers](<04_Job_parameters_associated_with_tab.md>)
5. [Limitations](<05_Limitations.md>)
