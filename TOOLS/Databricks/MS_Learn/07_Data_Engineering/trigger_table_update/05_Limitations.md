---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/trigger_table_update/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when source tables are updated - Limitations

[← Job parameters associated with table update triggers](<04_Job_parameters_associated_with_tab.md>) · [overview ↑](<_index.md>) · section 5/5 of [Trigger jobs when source tables are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Trigger a Lakeflow Job run when source tables are updated, so jobs run when new data is ready without a continuously running cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update](https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Table update triggers** have the following limitations:

- You can select up to 10 managed or Delta tables per trigger.
- For tables residing in locations without [file events](#table-update-triggers-with-file-events), a maximum of 1,000 jobs can be configured with a table update trigger.
- A maximum of 1,000 table update triggers on OpenSharing objects or system tables can be created per workspace.
- Cross-regulatory-domain OpenSharing is not supported for table update triggers.

Triggers on **Unity Catalog views** have the following additional limitations:

- Table update triggers only support monitoring Unity Catalog views or metric views that depend on tables that are also supported by table update triggers. Notably, the following views are not supported:

  - Views that use `read_files` (they can read from a supported table that reads files, but cannot directly use `read_files`).
  - Views that depend on tables that are not in Unity Catalog.
  - Views that depend on federated tables.
- Creation of triggers for views containing unsupported dependencies still succeed, but no job runs are triggered when an unsupported dependency is updated.
- Table update triggers monitor changes to the dependent tables of a view and considers the view updated if any of the dependent tables is updated. It is possible for a job run to be triggered for data changes that are filtered out by the view definition.
- Source tables for a view are counted towards the limit of 10 tables per trigger.

  - For example, if a view depends on 11 tables, it is not possible to use it in a table update trigger. Similarly a trigger with two views, each of which depends on 6 tables, counts as 12 tables.
- There is a separate limit of 10 dependent views per monitored view.

  - For example, if a view depends on 11 other views, it is not possible to use it in a table update trigger, even if this does not break the 10 tables per trigger rule.
