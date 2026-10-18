---
id: "TOOLS/Databricks/MS_Learn/25_Administration/lineage/01_Data_retention_Table_lineage_schem"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage system tables reference - Data retention + Table lineage schema

[← overview](<_index.md>) · [Column lineage schema →](<02_Column_lineage_schema.md>) · section 1/6 of [Lineage system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how view and analyze the table lineage and column lineage system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Data retention

Lineage system tables retain a rolling 1-year window of data. Events older than one year are removed on a rolling basis. For lineage history beyond one year, use Catalog Explorer or the lineage API, which indefinitely retain lineage captured after September 1, 2024.

## Table lineage table

The table lineage system table includes a record for each read or write event on a Unity Catalog table or path. This includes, but is not limited to, job runs, notebook runs, and dashboards updated with the read or write event.

**Table path**: This system table is located at `system.access.table_lineage`.

The table lineage system table uses the following schema.

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the Azure Databricks account. | `7af234db-66d7-4db3-bbf0-956098224879` |
| `metastore_id` | string | The ID of the Unity Catalog metastore. | `5a31ba44-bbf4-4174-bf33-e1fa078e6765` |
| `workspace_id` | string | The ID of the workspace | `123456789012345` |
| `entity_type` | string | The type of entity associated with the lineage record, if any. The value is `NOTEBOOK`, `JOB`, `PIPELINE`, `DASHBOARD_V3`, `DBSQL_DASHBOARD` (deprecated), `DBSQL_QUERY`, or NULL. Note: please see `entity_metadata` column for information on all entities involved in the lineage record. | `JOB` |
| `entity_id` | string | The ID of the entity associated with the lineage record, or NULL. Note: please see `entity_metadata` column for information on all entities involved in the lineage record. | `417306252667357` |
| `entity_run_id` | string | The unique run ID of the entity associated with the lineage record, or NULL. Note: please see `entity_metadata` column for information on all entities involved in the lineage record. | `688612062233399` |
| `source_table_full_name` | string | Three-part name to identify the source table. | `catalog.schema.table` |
| `source_table_catalog` | string | The catalog of the source table. | `catalog` |
| `source_table_schema` | string | The schema of the source table. | `schema` |
| `source_table_name` | string | The name of the source table. | `table` |
| `source_path` | string | Location in cloud storage of the source table, or the path if it's reading from cloud storage directly. | `abfss://my-container-name@storage-account-name.dfs.core.windows.net/table1` |
| `source_type` | string | The type of the source. The value is `TABLE`, `PATH`, `VIEW`, `MATERIALIZED_VIEW`, `METRIC_VIEW`, or `STREAMING_TABLE`. | `TABLE` |
| `target_table_full_name` | string | Three-part name to identify the target table. | `catalog.schema.table` |
| `target_table_catalog` | string | The catalog of the target table. | `catalog` |
| `target_table_schema` | string | The schema of the target table. | `schema` |
| `target_table_name` | string | The name of the target table. | `table` |
| `target_path` | string | Location in cloud storage of the target table. | `abfss://my-container-name@storage-account-name.dfs.core.windows.net/table1` |
| `target_type` | string | The type of the target. The value is `TABLE`, `PATH`, `VIEW`, `MATERIALIZED_VIEW`, `METRIC_VIEW`, or `STREAMING_TABLE`. | `TABLE` |
| `created_by` | string | The user who generated this lineage. This can be a Azure Databricks username, a Azure Databricks service principal ID, a Azure Databricks group name, “System-User”, or `NULL` if the user information cannot be captured. | `crampton.rods@email.com` |
| `event_time` | timestamp | The timestamp when the lineage was generated. Timezone information is recorded at the end of the value with `+00:00` representing UTC. | `2025-04-20T19:47:21.194+00:00` |
| `event_date` | date | The date when the lineage was generated. This is a partitioned column. | `2025-04-20` |
| `record_id` | string | The unique ID of the lineage record. This value is auto-generated and cannot be joined with any tables. | `3c5c8eed-87bb-3aa6-8a86-80d00d48299e` |
| `event_id` | string | The unique ID for a single lineage event. Multiple rows may share the same `event_id` if they were generated by the same event. This value is auto-generated and cannot be joined with any tables. | `ca123ff3-f3f8-332b-a832-0154a6327353` |
| `statement_id` | string | The unique ID of a query statement that generated the lineage event. This is a foreign key to join with [query history system table](<../query_history/_index.md>). This value is set when the query is run from a SQL warehouse or [serverless compute](<../../18_Compute/serverless.md#what-is-serverless>). | `1234526f-a6ac-475c-8601-e8637f8ee039` |
| `entity_metadata` | struct | Metadata about the entity responsible for the lineage event. | See [Entity metadata](#metadata) |
| `direct_access` | boolean | Whether the source is directly referenced by the query's target. When `true`, the source is directly connected to the query's target. When `false`, the source is an intermediate dependency discovered through view expansion. For example, if a query reads from a view, the lineage record for the view's underlying base table is recorded with `direct_access = false`. | `true` |

## Column lineage table

The column lineage table does not include events that do not have a source. For example, if you insert into a column using explicit values, it is not captured. If you read a column, it is captured whether or not you write the output.

**Table path**: This system table is located at `system.access.column_lineage`.
