---
id: "TOOLS/Databricks/MS_Learn/21_Tables/isolation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Isolation levels and write conflicts

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand isolation levels, write conflicts, and concurrency control for Delta Lake tables on Azure Databricks, and reduce failures from concurrent writes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Isolation levels and write conflict behavior determine what happens when concurrent operations read and write the same Delta Lake table on Azure Databricks.

When multiple jobs or users write to the same table at the same time, some of those writes can fail with a conflict exception. Use the pages in this section when you need to:

- Resolve or reduce failures from concurrent writes, such as `ConcurrentAppendException`. See [Conflict exceptions](<row_level_concurrency/04_Conflict_exceptions.md#conflict-exceptions>).
- Decide whether a table needs stronger isolation than the default. See [Isolation levels (WriteSerializable and Serializable)](<isolation_levels.md>).

Delta Lake guarantees ACID transactions between reads and writes:

- **Writers**: Multiple writers across multiple clusters can simultaneously modify a table partition. Writers see a consistent snapshot view of the table and writes occur in a serial order.
- **Readers**: Readers continue to see a consistent snapshot view of the table that the Azure Databricks job started with, even when a table is modified during a job.

See [What are ACID guarantees on Azure Databricks?](<../17_Architecture/acid.md>).

Note

Azure Databricks uses Delta Lake for all tables by default.

## Isolation topics

| Topic | Description |
| --- | --- |
| [Isolation levels (WriteSerializable and Serializable)](<isolation_levels.md>) | How the two isolation levels affect concurrent operations and how to configure them. |
| [Row-level concurrency](<row_level_concurrency/_index.md>) | How row-level conflict detection reduces write conflicts for concurrent operations on the same data files. |

For information about transaction isolation, snapshot behavior, and conflict handling, see [Transaction isolation](<transactions/_index.md>).

## Metadata change conflicts

Metadata changes might cause all concurrent write operations to fail. These operations include changes to table protocol, table properties, or data schema.

Streaming reads fail when they encounter a commit that changes table metadata. If you want the stream to continue, you must restart it. For recommended methods, see [Production considerations for Structured Streaming](<../07_Data_Engineering/production_5d6866/_index.md>).

Examples of queries that change metadata include:

```sql
-- Set a table property
ALTER TABLE table_name SET TBLPROPERTIES ('delta.isolationLevel' = 'Serializable')

-- Enable a feature using a table property and update the table protocol
ALTER TABLE table_name SET TBLPROPERTIES ('delta.enableDeletionVectors' = true);

-- Drop a table feature
ALTER TABLE table_name DROP FEATURE deletionVectors;

-- Upgrade to UniForm
REORG TABLE table_name APPLY (UPGRADE UNIFORM(ICEBERG_COMPAT_VERSION=2));

-- Update the table schema
ALTER TABLE table_name ADD COLUMNS (col_name STRING);
```

## Next steps

- [Transactions](<transactions/_index.md>)
