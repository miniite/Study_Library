---
id: "TOOLS/Databricks/MS_Learn/21_Tables/row_level_concurrency/01_Requirements_for_row_level_concurr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row-level concurrency - Requirements for row-level concurrency + Conflict matrix with row-level concurrency

[← overview](<_index.md>) · [Limitations for row-level concurrency →](<02_Limitations_for_row_level_concurre.md>) · section 1/4 of [Row-level concurrency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Row-level concurrency reduces write conflicts on Delta Lake tables by detecting changes at the row level, so concurrent writes to different rows don't conflict.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements for row-level concurrency

Row-level concurrency is automatically enabled when all of these requirements are met:

- Using Databricks Runtime 14.3 LTS and above.
- The source table doesn't use partitions.
- The source table has deletion vectors enabled. See [Deletion vectors in Databricks](<../deletion_vectors.md>).

Partitioned tables don't allow row-level concurrency. However, when deletion vectors are enabled, partitioned tables can still avoid conflicts between `OPTIMIZE` and write operations. See [Limitations for row-level concurrency](#rlc-limitations).

For Databricks Runtime versions before 14.3 LTS, see [Row-level concurrency legacy behavior](#rlc-preview).

For source tables with row-level concurrency, the following table shows how each pair of concurrent write operations behaves in each isolation level.

Concurrent metadata changes are an exception to every result in the table. A metadata change, such as an `ALTER TABLE` command or a write that updates the table schema, might cause all concurrent write operations to fail, including `INSERT`. See [Metadata change conflicts](<../isolation.md#metadata-conflicts>).

| Operation pair | WriteSerializable (default) | Serializable |
| --- | --- | --- |
| INSERT [(1)](#f1) + INSERT | Cannot conflict | Cannot conflict |
| INSERT + UPDATE, DELETE, MERGE INTO | Cannot conflict | Can conflict when modifying the same row. The `UPDATE`, `DELETE`, or `MERGE` operation fails, not the `INSERT`. |
| INSERT + OPTIMIZE | Cannot conflict | Cannot conflict |
| UPDATE, DELETE, MERGE INTO + UPDATE, DELETE, MERGE INTO | Can conflict when modifying the same row | Can conflict when modifying the same row |
| UPDATE, DELETE, MERGE INTO + OPTIMIZE | Can conflict when `ZORDER BY` is used. Cannot conflict otherwise. | Can conflict when `ZORDER BY` is used. Cannot conflict otherwise. |
| OPTIMIZE + OPTIMIZE | Can conflict when `ZORDER BY` is used. Cannot conflict otherwise. | Can conflict when `ZORDER BY` is used. Cannot conflict otherwise. |

**(1)** All `INSERT` operations in this table describe append operations that don't contain subqueries that read data from the same table. `INSERT` operations containing subqueries that read from the same table support the same concurrency as `MERGE`.

Note

- When a pair can conflict, only the operation that reads the affected data fails. An `INSERT` that appends data without reading the table isn't the operation that fails, so retry logic belongs on the concurrent `UPDATE`, `DELETE`, or `MERGE`.
- Tables with identity columns don't support concurrent transactions. See [Identity columns](<../generated_columns/_index.md>).
- `REORG` operations have isolation semantics identical to `OPTIMIZE` when rewriting data files. When you use `REORG` to apply an upgrade, table protocols change, which conflicts with all ongoing operations.

### Write conflicts without row-level concurrency

For source tables without row-level concurrency, the following table shows how each pair of concurrent write operations behaves in each isolation level.

Concurrent metadata changes are an exception to every result in the table. A metadata change, such as an `ALTER TABLE` command or a write that updates the table schema, might cause all concurrent write operations to fail, including `INSERT`. See [Metadata change conflicts](<../isolation.md#metadata-conflicts>).

| Operation pair | WriteSerializable (default) | Serializable |
| --- | --- | --- |
| INSERT [(1)](#f2) + INSERT | Cannot conflict | Cannot conflict |
| INSERT + UPDATE, DELETE, MERGE INTO | Cannot conflict | Can conflict. The `UPDATE`, `DELETE`, or `MERGE` operation fails, not the `INSERT`. See [Avoid conflicts using partitioning](#conflicts). |
| INSERT + OPTIMIZE | Cannot conflict | Cannot conflict |
| UPDATE, DELETE, MERGE INTO + UPDATE, DELETE, MERGE INTO | Can conflict. See [Avoid conflicts using partitioning](#conflicts). | Can conflict. See [Avoid conflicts using partitioning](#conflicts). |
| UPDATE, DELETE, MERGE INTO + OPTIMIZE | Cannot conflict in tables with deletion vectors enabled, unless `ZORDER BY` is used. Can conflict otherwise. | Cannot conflict in tables with deletion vectors enabled, unless `ZORDER BY` is used. Can conflict otherwise. |
| OPTIMIZE + OPTIMIZE | Cannot conflict in tables with deletion vectors enabled, unless `ZORDER BY` is used. Can conflict otherwise. | Cannot conflict in tables with deletion vectors enabled, unless `ZORDER BY` is used. Can conflict otherwise. |

**(1)** All `INSERT` operations in this table describe append operations that don't contain subqueries that read data from the same table. `INSERT` operations containing subqueries that read from the same table support the same concurrency as `MERGE`.

Note

- When a pair can conflict, only the operation that reads the affected data fails. An `INSERT` that appends data without reading the table isn't the operation that fails, so retry logic belongs on the concurrent `UPDATE`, `DELETE`, or `MERGE`.
- Tables with identity columns don't support concurrent transactions. See [Identity columns](<../generated_columns/_index.md>).
- `REORG` operations have isolation semantics identical to `OPTIMIZE` when rewriting data files. When you use `REORG` to apply an upgrade, table protocols change and conflict with all ongoing operations.
