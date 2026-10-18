---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/guidelines_for_online_index_operations/04_Resumable_index_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guidelines for online index operations - Resumable index considerations

[← Transaction log considerations](<03_Transaction_log_considerations.md>) · [Online default options →](<05_Online_default_options.md>) · section 4/5 of [Guidelines for online index operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Guidelines for online index operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `RESUMABLE` index option for `CREATE INDEX` and `ALTER INDEX` applies to SQL Server (`ALTER INDEX` starting with SQL Server 2017 (14.x), and `CREATE INDEX` starting with SQL Server 2019 (15.x)), Azure SQL Database, and Azure SQL Managed Instance. For more information, see [CREATE INDEX](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>) and [ALTER INDEX](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>).

To use the `RESUMABLE` option, you must also use the `ONLINE` option. When you perform resumable index create or rebuild, the following guidelines apply:

- You have better control over managing, planning, and extending index maintenance windows. You can pause and restart an index create or rebuild operation multiple times to fit your maintenance windows.

- You can recover from index create or rebuild failures (such as database failovers or running out of disk space) without having to restart the index operation from the beginning.

- When an index operation is paused, both the original index and the newly created one require disk space and need to be updated during DML operations.

- The `SORT_IN_TEMPDB = ON` option isn't supported.

- Disabled indexes aren't supported.

- Filtered indexes aren't supported.

> **Tip**
> Resumable index operations don't require a large transaction, allowing frequent log truncation during this operation and avoiding large log growth. The data required to resume and complete an index operation is stored in the data files of a database.

Generally, there's no performance difference between resumable and nonresumable online index operations. For resumable `CREATE INDEX`, there's a constant overhead that might cause noticeably slower operations for smaller tables.

When a resumable index operation is paused:

- For mostly read workloads, the performance degradation is insignificant.
- For update-heavy workloads, you might experience some throughput degradation depending on the workload specifics.

Generally, there's no difference in defragmentation quality between resumable and nonresumable online index create or rebuild.

While an online index operation is paused, any transaction that requires a table-level exclusive (`X`) lock on the table that contains the paused index fails. For example, this might occur with `INSERT ... WITH (TABLOCK)` operations. In this case, you get error 10637:

```output
Cannot perform this operation on '<object name>' with ID (<object ID>) as one or more indexes are currently in resumable index rebuild state. Please refer to sys.index_resumable_operations for more details.
```

To resolve error 10637, remove the `TABLOCK` hint from your transaction, or unpause the index operation and wait for it to complete before attempting your transaction again.
