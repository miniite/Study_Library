---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/quickstart_lakebase_cdf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store Postgres changes in the lakehouse

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-lakebase-cdf)

<!-- explainer:start -->
> **From Microsoft Learn** - Store Lakebase Postgres changes as a Unity Catalog Delta table with Lakebase CDF. Every insert, update, and delete appears in the change feed.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The Lakebase Change Data Feed feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Set up Lakebase Change Data Feed (CDF) on a Postgres table, then watch row-level changes appear in the destination Delta table.

**Steps:** ① [Enable change capture](#step-1-enable-change-capture) → ② [Start the feed](#step-2-start-the-feed) → ③ [Follow a row into the lakehouse](#step-3-follow-a-row-into-the-lakehouse) → ④ [Change the row, see it flow through](#step-4-change-the-row-see-it-flow-through)

Note

This is a quickstart. For complete documentation, see [Lakebase Change Data Feed](<lakebase_cdf/_index.md>).

## Prerequisites

- Make sure you completed [Get a Postgres database](<get_started.md>). You need a Lakebase project with the `playing_with_lakebase` sample table.
- A Unity Catalog catalog and schema where you have `CREATE TABLE` permission.

## Step 1: Enable change capture

Postgres needs full row data in the write-ahead log for CDF to work. Setting replica identity to full tells Postgres to record both the old and new row state for every change.

In the Lakebase SQL Editor, run:

```sql
ALTER TABLE playing_with_lakebase REPLICA IDENTITY FULL;
```

Learn more: [Set replica identity on all tables in a schema and auto-apply it to new tables](<lakebase_cdf/04_Set_up_Lakebase_CDF.md#step-1-set-replica-identity-full>)

## Step 2: Start the feed

Lakebase CDF is configured at the schema level. Every current and future table in the source schema is included automatically, so you don't pick individual tables.

From your production branch, open **Branch overview** by clicking the branch name in the top breadcrumb, then open the **Lakebase CDF** tab and click **Start**. Choose `public` as the source schema, then pick a destination Unity Catalog catalog and schema. The initial snapshot begins immediately, and `lb_playing_with_lakebase_history` appears as a Delta table in your destination.

![Start dialog with source and destination selection.](<../_media/lakehouse_sync_start_sync_dialog_dbb6ea_55dd98.png>)

Learn more: [Start the change data feed](<lakebase_cdf/04_Set_up_Lakebase_CDF.md#step-2-start-the-change-data-feed>)

## Step 3: Follow a row into the lakehouse

Pick a row from Lakebase. Take a look at row `id=2`:

```sql
SELECT * FROM playing_with_lakebase WHERE id = 2;
```

Now find the same row in the Delta history table. Switch to a Databricks SQL warehouse or notebook and run:

```sql
SELECT * FROM <catalog>.<schema>.lb_playing_with_lakebase_history
WHERE id = 2;
```

Replace `<catalog>` and `<schema>` with the destination you chose in Step 2. You'll see row `id=2` with the same `name` and `value` as in Lakebase, plus extra columns. The initial snapshot wrote every existing row into Delta as an `insert` event, which is what that row represents.

Those extra columns describe what kind of event each row represents (`_pg_change_type`), when it happened (`_timestamp`), and the Postgres ordering info (`_pg_lsn`, `_pg_xid`).

Learn more: [Destination table schema](<lakebase_cdf/06_Destination_table_schema.md#destination-table-schema>) | [Data type mapping](<lakebase_cdf/08_Data_type_mapping.md#data-type-mapping>)

## Step 4: Change the row, see it flow through

Back in the Lakebase SQL Editor, update row `id=2`:

```sql
UPDATE playing_with_lakebase SET value = 55.5 WHERE id = 2;
```

Wait a few seconds for the change to appear in the feed, then re-query the history table:

```sql
SELECT id, value, _pg_change_type, _timestamp
FROM <catalog>.<schema>.lb_playing_with_lakebase_history
WHERE id = 2
ORDER BY _pg_lsn DESC;
```

![Delta history table showing three rows for id=2: update_preimage, update_postimage, and insert](<../_media/quickstart_lakehouse_sync_row_history_ca_ca93a5.png>)

Row `id=2` now appears three times: the original `insert`, an `update_preimage` with the old value, and an `update_postimage` with the new value. Every change to the row becomes a new history row, so you always have a complete audit trail. Deletes work the same way, appending one row with `_pg_change_type = 'delete'`.

Learn more: [Common change patterns](<lakebase_cdf/06_Destination_table_schema.md#common-change-patterns>) | [Build downstream pipelines](<lakebase_cdf/07_Build_downstream_pipelines.md#build-downstream-pipelines>)

## Next steps

- **Build a downstream pipeline:** Turn the history table into a live aggregate with a [materialized view, Lakeflow pipelines, or Structured Streaming](<lakebase_cdf/07_Build_downstream_pipelines.md#build-downstream-pipelines>).
- **Run analytics:** Query your Delta history tables with [Databricks SQL](<../09_Data_warehousing/sql.md>).
- **Use the bronze layer:** Plug the history table into a [medallion architecture](<../17_Architecture/medallion/_index.md>).
- **Review production limits:** See [limitations and troubleshooting](<lakebase_cdf/_index.md>) and [schema change management](<lakebase_cdf/08_Data_type_mapping.md#managing-schema-changes>).
- **Explore Lakebase:** [Core concepts](<core_concepts.md>) | [Lakebase](<projects.md>)
