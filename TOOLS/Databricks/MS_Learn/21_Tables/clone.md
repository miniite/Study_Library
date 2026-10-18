---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/iceberg/clone"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clone a managed table that uses Iceberg

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/iceberg/clone)

<!-- explainer:start -->
> **From Microsoft Learn** - Use `DEEP CLONE` in Unity Catalog to create a full, independent copy of a managed table using Iceberg, including data files, metadata, schema, and partitioning. Deep clones do not copy table history.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/iceberg/clone](https://learn.microsoft.com/en-us/azure/databricks/iceberg/clone); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a full, independent copy of a managed table that uses Iceberg with `DEEP CLONE`. A deep clone copies both the data files and the table metadata to a new managed table using Iceberg in Unity Catalog.

Managed tables using Iceberg support only deep cloning. Shallow cloning and format conversion during cloning are not supported.

## Clone methods for Iceberg tables

The clone operation you use depends on your source and target table types:

| Source | Target | Operation |
| --- | --- | --- |
| Managed table using Iceberg | Managed table using Iceberg | `DEEP CLONE`. |
| Foreign Iceberg | Managed table using Iceberg | `DEEP CLONE`. See [Clone a foreign Iceberg table to a managed table using Iceberg](#clone-foreign-iceberg). |
| Parquet or foreign Iceberg | Managed or external Delta Lake | Incremental clone. See [Incrementally clone Parquet and Apache Iceberg tables to Delta Lake](https://learn.microsoft.com/en-us/azure/databricks/ingestion/data-migration/clone-parquet). |

To create a managed table using Iceberg from query results instead of cloning an existing table, use `CREATE TABLE ... AS SELECT`. See [CREATE TABLE [USING]](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-using).

`SHALLOW CLONE` isn't supported for Iceberg tables. See [Limitations](#limits).

## Requirements

To deep clone a managed table using Iceberg, you need:

- Databricks Runtime 16.4 LTS or above.
- `SELECT` privileges on the source table.
- If replacing an existing table, `CREATE TABLE` privileges on the target schema, or `MODIFY` privileges on the target table.
- [Predictive optimization](<predictive_optimization/_index.md>) enabled on the target catalog or schema.

## Deep clone a managed table using Iceberg

Use `CREATE TABLE ... DEEP CLONE` to copy a managed table using Iceberg:

```sql
CREATE TABLE <catalog>.<schema>.<target-table>
DEEP CLONE <catalog>.<schema>.<source-table>;
```

To replace an existing target table:

```sql
CREATE OR REPLACE TABLE <catalog>.<schema>.<target-table>
DEEP CLONE <catalog>.<schema>.<source-table>;
```

To create the target only if it does not already exist:

```sql
CREATE TABLE IF NOT EXISTS <catalog>.<schema>.<target-table>
DEEP CLONE <catalog>.<schema>.<source-table>;
```

For full `CREATE TABLE CLONE` syntax, see [CREATE TABLE CLONE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-clone).

### Archive a production table

To create an independent snapshot of a production table for archival or compliance purposes:

```sql
CREATE TABLE prod_catalog.archive.orders_snapshot_may2026
DEEP CLONE prod_catalog.main.orders;
```

### Copy a table to a development environment

To clone a production table to a development catalog for safe experimentation without affecting production data:

```sql
CREATE OR REPLACE TABLE dev_catalog.test.orders
DEEP CLONE prod_catalog.main.orders;
```

## Clone a foreign Iceberg table to a managed table using Iceberg

You can use `DEEP CLONE` to migrate a foreign Iceberg table into Unity Catalog as a managed table using Iceberg. The clone copies all data and metadata into Unity Catalog storage. The original files managed by the external catalog aren't reused.

```sql
CREATE TABLE <uc-catalog>.<schema>.<target-table>
DEEP CLONE <foreign-catalog>.<schema>.<source-table>;
```

After the clone completes, the target table is a fully managed table using Iceberg in Unity Catalog, independent of the source catalog.

Note

Zero-copy migration from a foreign catalog is not supported. See [Limitations](#limits).

## Set table properties on a deep clone

You can't set Iceberg table properties in the `DEEP CLONE` statement. To add or override properties on the cloned table, use `ALTER TABLE SET TBLPROPERTIES` after the clone completes.

For example, to set custom properties to record the source of a clone used as a snapshot:

```sql
CREATE TABLE prod_catalog.archive.orders_snapshot
DEEP CLONE prod_catalog.main.orders;

ALTER TABLE prod_catalog.archive.orders_snapshot
SET TBLPROPERTIES (
  'archive.source' = 'prod_catalog.main.orders',
  'archive.created_date' = '2026-05-11'
);
```

## Clone behavior

Important considerations for deep clone behavior:

- A deep clone is a complete, independent copy of the source table. Changes to the clone do not affect the source, and changes to the source do not affect the clone.
- A deep clone has an independent snapshot history. Time travel on the clone uses the clone's history, not the source's history.
- The schema, partitioning information, and table properties are copied to the deep clone. Unity Catalog tags are not copied.
- After creation, Unity Catalog manages the clone independently with predictive optimization.

## Limitations

- Shallow cloning isn't supported for managed tables using Iceberg.
- Unity Catalog doesn't support zero-copy conversion of foreign Iceberg tables to managed tables using Iceberg. You must use `DEEP CLONE`. All data is copied to Unity Catalog storage during the clone operation.
- Deep clones don't copy table history, which affects time travel queries.
- You can't change the table format during cloning. The target is always a managed table using Iceberg.
- You can't set table properties during cloning. Use `ALTER TABLE SET TBLPROPERTIES` after the deep clone completes. See [Set table properties on a deep clone](#set-tbl-props).
