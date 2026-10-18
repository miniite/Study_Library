---
id: "TOOLS/Databricks/MS_Learn/21_Tables/row_level_concurrency/04_Conflict_exceptions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row-level concurrency - Conflict exceptions

[← Avoid conflicts using partitioning](<03_Avoid_conflicts_using_partitioning.md>) · [overview ↑](<_index.md>) · section 4/4 of [Row-level concurrency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Row-level concurrency reduces write conflicts on Delta Lake tables by detecting changes at the row level, so concurrent writes to different rows don't conflict.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency](https://learn.microsoft.com/en-us/azure/databricks/optimizations/isolation/row-level-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a transaction conflict occurs, you observe one of these exceptions:

### ConcurrentAppendException

This exception occurs when a concurrent operation adds files in the same partition (or anywhere in an unpartitioned table) that your operation reads. The file additions might be caused by `INSERT`, `DELETE`, `UPDATE`, or `MERGE` operations.

With the default WriteSerializable isolation level, files added by `INSERT` operations that append data without reading any data don't conflict with any operation. If the isolation level is Serializable, any appends may conflict.

Important

A conflict can still occur in WriteSerializable mode if multiple concurrent `DELETE`, `UPDATE`, or `MERGE` operations might reference values appended by an `INSERT` operation. The `DELETE`, `UPDATE`, or `MERGE` operation is the one that fails, because it reads the appended data. To avoid this:

- Ensure concurrent `DELETE`, `UPDATE`, or `MERGE` operations don't read the appended data
- Have at most one `DELETE`, `UPDATE`, or `MERGE` operation that can read the appended data

### ConcurrentDeleteReadException

This exception occurs when a concurrent operation deletes a file that your operation read. Common causes are `DELETE`, `UPDATE`, or `MERGE` operations that rewrite files.

### ConcurrentDeleteDeleteException

This exception occurs when a concurrent operation deletes a file that your operation also deletes. This could be caused by two concurrent compaction operations rewriting the same files.

### MetadataChangedException

This exception occurs when a concurrent transaction updates the metadata of a Delta Lake table. Common causes are `ALTER TABLE` operations or writes that update the table schema.

### ConcurrentTransactionException

This exception occurs if a streaming query using the same checkpoint location is started multiple times concurrently and tries to write to the Delta Lake table at the same time. Never run two streaming queries with the same checkpoint location concurrently.

### ProtocolChangedException

This exception can occur when:

- Your Delta Lake table is upgraded to a new protocol version (you might need to upgrade your Databricks Runtime)
- Multiple writers are creating or replacing a table at the same time
- Multiple writers are writing to an empty path at the same time

See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).

## Row-level concurrency legacy behavior

In Databricks Runtime 13.3 LTS, row-level concurrency uses legacy behavior:

- Requires deletion vectors. See [Deletion vectors in Databricks](<../deletion_vectors.md>).
- Tables with liquid clustering automatically enable row-level concurrency.

## Additional resources

- [Isolation levels (WriteSerializable and Serializable)](<../isolation_levels.md>)
- [Transactions](<../transactions/_index.md>)
- [Deletion vectors in Databricks](<../deletion_vectors.md>)
- [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>)
