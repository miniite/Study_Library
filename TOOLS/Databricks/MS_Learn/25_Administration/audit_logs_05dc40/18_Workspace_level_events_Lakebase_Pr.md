---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/18_Workspace_level_events_Lakebase_Pr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Lakebase Provisioned events

[← Workspace-level events - Lakeflow pipelines events](<17_Workspace_level_events_Lakeflow_pi.md>) · [Workspace-level events - Lakebase Postgres events →](<19_Workspace_level_events_Lakebase_Po.md>) · section 18/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Lakebase Provisioned](<../../08_Lakebase_Postgres/instances.md>).

These events are logged under the `service_name` of `databaseInstances`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createDatabaseInstance` | A user creates a new database instance. | - `name` - `capacity` |
| `getDatabaseInstance` | A user queries for a database instance. | - `name` |
| `listDatabaseInstance` | A user queries for all database instances. | none |
| `updateDatabaseInstance` | A user updates properties on an existing instance. For example, its capacity or whether it is paused. | - `capacity` - `stopped` |
| `deleteDatabaseInstance` | A user hard deletes an instance. | - `name` - `force` - `purge` |
| `changeDatabaseInstanceAcl` | A user modifies permissions on a database instance. | none |
| `createDatabaseCatalog` | A user creates and registers a catalog in Unity Catalog for an existing database. | - `name` - `database_name` - `database_instance_name` |
| `deleteDatabaseCatalog` | A user unregisters a registered catalog from Unity Catalog. | - `name` |
| `getDatabaseCatalog` | A user queries for a database catalog. | - `name` |
| `createDatabaseTable` | A user creates a table inside a database on a database instance. | - `name` - `database_instance_name` - `database_name` |
| `getDatabaseTable` | A user queries for a database table. | - `name` |
| `deleteDatabaseTable` | A user deletes a database table from Unity Catalog. | - `name` |
| `createSyncedDatabaseTable` | A user creates a synced table inside a database on a database instance. | - `name` - `spec` - `scheduling_policy` - `source_table_full_name` - `primary_key_columns` |
| `getSyncedDatabaseTable` | A user queries for a synced table. | - `name` |
| `deleteSyncedDatabaseTable` | A user deletes a synced table from Unity Catalog. | - `name` |
