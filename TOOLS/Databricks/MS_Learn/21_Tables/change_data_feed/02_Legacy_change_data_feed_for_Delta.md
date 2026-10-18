---
id: "TOOLS/Databricks/MS_Learn/21_Tables/change_data_feed/02_Legacy_change_data_feed_for_Delta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use change data feed on Azure Databricks - Legacy change data feed for Delta Lake

[← Automatic change data feed](<01_Automatic_change_data_feed.md>) · [Limitations →](<03_Limitations.md>) · section 2/3 of [Use change data feed on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use automatic and legacy change data feed to track row-level changes for Delta Lake and Apache Iceberg v3 tables on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed](https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Legacy change data feed requires manual configuration for individual Delta Lake tables. Because change data feed isn't included in the Apache Iceberg spec, Apache Iceberg tables aren't supported. Databricks recommends that you migrate to automatic change data feed. See [Migrate from legacy change data feed](#migrate).

When legacy change data feed is turned on, the runtime records *change events* for all the data written into the table. This includes the row data along with metadata that indicates whether the specified row was inserted, deleted, or updated.

Legacy change data feed uses the same `readChangeFeed` and `table_changes()` reading APIs as automatic change data feed. See [Incrementally process change data](#incrementally-process-change-data) and [Read changes in batch queries](#batch).

### Turn on legacy change data feed

You must explicitly turn on legacy change data feed on individual tables. Use one of the following methods:

#### New table

Set the table property `delta.enableChangeDataFeed = true` in the `CREATE TABLE` command.

```sql
CREATE TABLE student (id INT, name STRING, age INT)
  TBLPROPERTIES (delta.enableChangeDataFeed = true)
```

Note

If you turn off legacy change data feed for any interval of time and then turn it on again, the interval will not be queryable. Use automatic change data feed to query changes during the interval. See [Automatic change data feed](#auto-cdf).

#### Existing table

Set the table property `delta.enableChangeDataFeed = true` in the `ALTER TABLE` command.

```sql
ALTER TABLE myDeltaTable
  SET TBLPROPERTIES (delta.enableChangeDataFeed = true)
```

### Storage considerations

Managed tables record data changes efficiently and might use other features to optimize storage layout.

With legacy change data feed, you must consider the following storage behavior:

- You might see small increase in storage costs because changes might be recorded in separate files.
- Some operations, such as insert-only or full-partition deletions, don't generate change data files. Azure Databricks computes the change data feed directly from the transaction log.
- Change data files use the table's retention policy. The `VACUUM` command deletes change data files, and changes from the transaction log use checkpoint retention policy.

Databricks recommends that you don't attempt to reconstruct the change data feed by directly querying change data files. Always use Delta Lake and Apache Iceberg APIs.
