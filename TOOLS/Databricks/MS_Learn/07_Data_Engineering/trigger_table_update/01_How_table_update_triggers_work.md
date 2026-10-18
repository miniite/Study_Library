---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/trigger_table_update/01_How_table_update_triggers_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when source tables are updated - How table update triggers work

[← overview](<_index.md>) · [Add a table update trigger →](<02_Add_a_table_update_trigger.md>) · section 1/5 of [Trigger jobs when source tables are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Trigger a Lakeflow Job run when source tables are updated, so jobs run when new data is ready without a continuously running cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update](https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A table update trigger checks for table updates, and when a table is updated, the job is run. The trigger can run when one table updates, or when all tables being monitored by the trigger are updated. Table update triggers do not incur additional costs other than cloud provider costs associated with listing tables and reading updates from the storage location.

A table update trigger can be configured to monitor one or more tables for data changes such as updates, merges, and deletes. These tables can be Unity Catalog Delta and Iceberg managed tables, Unity Catalog external tables backed by Delta Lake, materialized views, streaming tables, and Unity Catalog views or metric views that depend on supported tables. When selecting multiple tables, you can specify if a job is triggered when any or all of the tables are updated.

You can also configure triggers on OpenSharing tables and views and on system tables. See [Add a trigger to OpenSharing and system tables](#trigger-on-ds-and-sys).

## Requirements

The principal configured in the job's **Run as** field must have `SELECT` permissions on every object the trigger monitors, because the trigger reads each object's metadata and change history to detect updates. This applies to all supported sources:

- **Unity Catalog tables**: `SELECT` on the table, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema.
- **Unity Catalog views**: `SELECT` on the view's underlying tables.
- **OpenSharing shared objects and system tables**: `SELECT` on the shared object or system table.

If the **Run as** principal does not have `SELECT` on a monitored object, the trigger fails to evaluate and the job does not run. To review or change the identity a job runs as, see [Configure the Run as user for job runs](<../privileges_e21d18/_index.md>).
