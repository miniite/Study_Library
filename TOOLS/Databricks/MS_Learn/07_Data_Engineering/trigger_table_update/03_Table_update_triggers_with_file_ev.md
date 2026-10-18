---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/trigger_table_update/03_Table_update_triggers_with_file_ev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when source tables are updated - Table update triggers with file events

[← Add a table update trigger](<02_Add_a_table_update_trigger.md>) · [Job parameters associated with table update triggers →](<04_Job_parameters_associated_with_tab.md>) · section 3/5 of [Trigger jobs when source tables are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Trigger a Lakeflow Job run when source tables are updated, so jobs run when new data is ready without a continuously running cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update](https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For best performance and scalability, [enable file events](<../../06_Data_guides/manage_external_locations/_index.md>) on the external location where the tables are stored. This one-time setup step improves the efficiency of table update triggers and unlocks other features, including more performant [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode#file-events) and [file arrival triggers](<../file_arrival_triggers/_index.md>).

When file events are enabled, Databricks automatically tracks ingestion metadata using cloud provider change notifications, resulting in faster and more efficient table updates.

If your tables are in the metastore root-level storage, first convert them to an [external location](<../../27_Unity_Catalog/manage_metastore/_index.md>), then [enable file events](<../../06_Data_guides/manage_external_locations/_index.md>) on that location.

For common questions about file events, see [File events FAQ](<../../06_Data_guides/file_events_faq.md>).
