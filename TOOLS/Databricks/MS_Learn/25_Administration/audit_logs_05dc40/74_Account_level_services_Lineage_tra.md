---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/74_Account_level_services_Lineage_tra"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Lineage tracking events

[← Account-level services - Unity Catalog events](<73_Account_level_services_Unity_Catal.md>) · [Account-level services - OpenSharing events →](<75_Account_level_services_OpenSharing.md>) · section 74/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 74/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level, so `workspace_id` is recorded as `0`. The originating workspace ID is included in `request_params.workspace_id`. This service includes events related to [data lineage](<../../27_Unity_Catalog/data_lineage/_index.md>).

Note

Lineage tracking is a workspace feature, but its audit events appear at the account level in `system.access.audit` because Unity Catalog is an account-scoped service where a single metastore serves multiple workspaces. To scope lineage tracking events to a specific workspace, filter by `request_params.workspace_id`:

```sql
SELECT * FROM system.access.audit
WHERE service_name = 'lineageTracking'
AND request_params.workspace_id = '<workspace_id>'
```

These events are logged under the `service_name` of `lineageTracking`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `listColumnLineages` | A user accesses the list of the upstream or downstream columns of a column. | - `table_name` - `column_name` - `lineage_direction`: The lineage direction (`UPSTREAM` or `DOWNSTREAM`). |
| `listSecurableLineagesBySecurable` | A user accesses the list of the upstream or downstream securables of a securable. | - `securable_full_name` - `securable_type` - `lineage_direction`: The lineage direction (`UPSTREAM` or `DOWNSTREAM`). - `metastore_id` - `page_size` - `page_token` - `securable_response_filter` - `start_timestamp` - `subsecurable_id` - `workspace_id` |
| `listEntityLineagesBySecurable` | A user accesses the list of entities (notebooks, jobs, etc.) that write to or read a securable. | - `securable_full_name` - `securable_type` - `lineage_direction`: The lineage direction (`UPSTREAM` or `DOWNSTREAM`). - `entity_response_filter`: The entity type (notebook, job, dashboard, pipeline, query, serving endpoint, etc.). - `metastore_id` - `page_size` - `start_timestamp` - `subsecurable_id` - `workspace_id` |
| `getColumnLineages` | A user gets the column lineages for a table and its column. | - `table_name` - `column_name` - `metastore_id` - `only_downstream` - `only_upstream` - `workspace_id` |
| `getTableEntityLineages` | A user gets the upstream and downstream lineages of a table. | - `table_name` - `include_entity_lineage` - `include_downstream` - `include_upstream` - `metastore_id` - `workspace_id` |
| `getJobTableLineages` | A user gets the upstream and downstream table lineages of a job. | - `job_id` - `max_result` - `metastore_id` - `workspace_id` |
| `getFunctionLineages` | A user gets the upstream and downstream securables and entities (notebooks, jobs, etc.) of a function. | - `function_name` |
| `getModelVersionLineages` | A user gets the upstream and downstream securables and entities (notebooks, jobs, etc.) of a model and its version. | - `model_name` - `version` - `metastore_id` - `workspace_id` |
| `getEntityTableLineages` | A user gets the upstream and downstream tables of an entity (notebooks, jobs, etc.). | - `entity_type` - `entity_id` - `max_downstreams` - `max_upstreams` - `metastore_id` - `workspace_id` |
| `getFrequentlyJoinedTables` | A user gets the frequently joined tables for a table. | - `table_name` - `include_columns` - `limit_size` - `metastore_id` - `workspace_id` |
| `getFrequentQueryByTable` | A user gets the frequent queries for a table. | - `source_table_name` - `limit_size` - `metastore_id` - `workspace_id` |
| `getFrequentUserByTable` | A user gets the frequent users for a table. | - `table_name` - `limit_size` - `metastore_id` - `workspace_id` |
| `getTablePopularityByDate` | A user gets the popularity (query count) for a table for the past month. | - `table_name` - `metastore_id` - `workspace_id` |
| `getPopularEntities` | A user gets the popular entities (notebooks, jobs, etc.) for a table. | - `scope`: Specifies the scope for retrieving popular entities, either from the workspace or table name. - `table_name` - `limit_size` - `metastore_id` - `workspace_id` |
| `getPopularTables` | A user gets the table popularity info for a list of tables. | - `scope`: Specifies the scope for retrieving popular tables, either from the metastore or the table list. - `table_name_list` - `metastore_id` - `workspace_id` |
| `listCustomLineages` | A user lists custom lineages for an entity. | - `entity_id` - `lineage_direction` - `metastore_id` - `page_size` - `workspace_id` |
| `listSecurableByEntityEvent` | A user lists securables associated with entity events. | - `entity_id` - `entity_type` - `lineage_direction` - `metastore_id` - `page_size` - `page_token` - `securable_response_filter` - `start_timestamp` - `workspace_id` |
