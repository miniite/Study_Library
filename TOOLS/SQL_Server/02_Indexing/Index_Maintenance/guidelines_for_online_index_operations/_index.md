---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/guidelines_for_online_index_operations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guidelines for online index operations

**Learn page, split into 5 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations)

<!-- explainer:start -->
> **From Microsoft Learn** - Guidelines for online index operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

When you perform online index operations, the following guidelines apply:

- Clustered indexes must be created, rebuilt, or dropped offline when the underlying table contains the following large object (LOB) data types: **image**, **ntext**, and **text**.

- Nonunique nonclustered indexes can be created online when the table has columns using the LOB data types but none of these columns are used in the index definition as either key or included columns.

- Indexes on local temp tables can't be created, rebuilt, or dropped online. This restriction doesn't apply to indexes on global temp tables.

- You can start an online index operation as a resumable operation by using the `RESUMABLE` clause of [CREATE INDEX](<../../Index_DDL_Reference/create_index_transact_sql/_index.md>) or [ALTER INDEX](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>). A resumable index operation can restart after an unexpected failure, database failover, or an `ALTER INDEX PAUSE` command and continue from where it was interrupted.

> **Note**
> Online index operations aren't available in every edition of SQL Server. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

The following table shows the index operations that can be performed online, the indexes that are excluded from these online operations, and resumable index restrictions. Additional restrictions are also included.

| Online index operation | Excluded indexes | Other restrictions |
| --- | --- | --- |
| `ALTER INDEX REBUILD` | Disabled clustered index or disabled indexed view<br /><br />XML index<br /><br />Index on a local temp table | Specifying the keyword `ALL` can cause the operation to fail when the table contains an excluded index.<br /><br />Additional restrictions on rebuilding disabled indexes apply. For more information, see [Disable indexes and constraints](<../disable_indexes_and_constraints.md>). |
| `CREATE INDEX` | XML index<br /><br />Initial unique clustered index on a view<br /><br />Index on a local temp table | |
| `CREATE INDEX WITH DROP_EXISTING` | Disabled clustered index or disabled indexed view<br /><br />Index on a local temp table<br /><br />XML index | |
| `DROP INDEX` | Disabled index<br /><br />XML index<br /><br />Nonclustered index<br /><br />Index on a local temp table | Multiple indexes can't be specified within a single statement. |
| `ALTER TABLE ADD CONSTRAINT` (`PRIMARY KEY` or `UNIQUE`) | Index on a local temp table<br /><br />Clustered index | Only one subclause is allowed at a time. For example, you can't add and drop `PRIMARY KEY` or `UNIQUE` constraints in the same `ALTER TABLE` statement. |
| `ALTER TABLE DROP CONSTRAINT` (`PRIMARY KEY` or `UNIQUE`) | Clustered index | |

The underlying table can't be modified, truncated, or dropped while an online index operation is in progress.

The online option setting (`ON` or `OFF`) specified when you create or drop a clustered index is applied to any nonclustered indexes that must be rebuilt. For example, if the clustered index is built online by using `CREATE INDEX WITH DROP_EXISTING, ONLINE = ON`, all associated nonclustered indexes are also recreated online.

When you create or rebuild a `UNIQUE` index online, the index builder and a concurrent user transaction might try to insert the same key, therefore violating uniqueness. If a row entered by a user is inserted into the new index (target) before the original row from the source table is moved to the new index, the online index operation fails.

Although not common, the online index operation can cause a deadlock when it interacts with database updates because of user or application activities. In these rare cases, the user or application activity is selected as the deadlock victim.

You can perform concurrent online index DDL operations on the same table or view only when you're creating multiple new nonclustered indexes, or reorganizing nonclustered indexes. All other online index operations performed at the same time fail. For example, you can't create a new index online while rebuilding an existing index online on the same table.

An online operation can't be performed when an index contains a column of the large object type, and the same transaction makes data modifications before the online index operation starts. To work around this issue, move the online index operation outside of the transaction, or move it before any data modifications in the same transaction.

## Sections (read in order)

1. [Disk space considerations](<01_Disk_space_considerations.md>)
2. [Performance considerations](<02_Performance_considerations.md>)
3. [Transaction log considerations](<03_Transaction_log_considerations.md>)
4. [Resumable index considerations](<04_Resumable_index_considerations.md>)
5. [Online default options](<05_Online_default_options.md>)
