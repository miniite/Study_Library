---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/06_Destination_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Destination table schema

[← Add a table to a running feed](<05_Add_a_table_to_a_running_feed.md>) · [Build downstream pipelines →](<07_Build_downstream_pipelines.md>) · section 6/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

CDF writes one Delta table per source table, named `lb_<table_name>_history` in your destination catalog and schema. In addition to your source columns, each row carries these system columns:

| Column | Type | Description |
| --- | --- | --- |
| `_pg_change_type` | TEXT | Operation type: `insert`, `delete`, `update_preimage`, or `update_postimage`. |
| `_pg_lsn` | BIGINT | Postgres Log Sequence Number. |
| `_pg_xid` | INTEGER | Postgres Transaction ID. |
| `_timestamp` | TIMESTAMP | Timestamp when the change was processed (without timezone). |
| `_sort_by` | BIGINT | Monotonic sort key used to order all changes. |

### Common change patterns

- **Initial snapshot:** The first time CDF runs on an existing Lakebase table, each existing row is written with `_pg_change_type = 'insert'`.
- **Updates:** An update produces two rows: one with `_pg_change_type = 'update_preimage'` (old row) and one with `_pg_change_type = 'update_postimage'` (new row).
- **Deletes:** A delete produces one row with `_pg_change_type = 'delete'`.

These are the same change events as [Delta Change Data Feed](<../../21_Tables/change_data_feed/_index.md>), so the same downstream patterns apply.

### Operational behavior

- **Naming collisions:** If two source tables would map to the same destination name (for example, `sales.users` and `marketing.users` both mapping to `lb_users_history`), CDF writes the first to `lb_users_history` and auto-suffixes the second to `lb_users_history_1`. You can rename either destination table in Unity Catalog and the feed continues to work.
- **Schema-level scope:** When you start CDF on a Lakebase schema, every current and future table in that schema is included. A table is only synced if it contains data, so it must have at least one row to appear in the destination.
- **Dropped source tables:** If you drop a table in Lakebase, the destination Delta table in Unity Catalog is preserved.
