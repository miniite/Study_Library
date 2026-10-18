---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/trigger_table_update/04_Job_parameters_associated_with_tab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when source tables are updated - Job parameters associated with table update triggers

[← Table update triggers with file events](<03_Table_update_triggers_with_file_ev.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Trigger jobs when source tables are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Trigger a Lakeflow Job run when source tables are updated, so jobs run when new data is ready without a continuously running cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update](https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use table update triggers for a job, three new dynamic value references are available to use as parameter values in the job.

- `{{job.trigger.table_update.updated_tables}}` - A JSON list of tables updated since the last job run.
- `` {{job.trigger.table_update.`<catalog.schema.table>`.commit_timestamp.iso_datetime}} `` - the most recent commit timestamp that triggered the job run.
- `` {{job.trigger.table_update.`<catalog.schema.table>`.version}} `` - the most recent commit version that triggered the job run.

For `commit_timestamp` and `version`, there are multiple versions of the dynamic value reference. Each table monitored has a `<catalog.schema.table>` with the fully qualified name of the table for which you want data. If there is only one table being monitored in the trigger, you see a value without the `<catalog.schema.table>`. For example, you can use `{{job.trigger.table_update.commit_timestamp.iso_datetime}}`.

For more information on job parameters, see [Parameterize jobs](<../parameters_60d125.md>).

## Receive notifications of failed table update triggers

To be notified if a table update trigger fails to evaluate, configure email or system destination notifications on job failure. See [Add notifications on a job](<../notifications.md>).
