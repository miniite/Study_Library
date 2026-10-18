---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/25_Row_versioning_based_isolation_lev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Row versioning-based isolation levels in the Database Engine - Enable row versioning-based isolation levels

[← Row versioning-based isolation levels in the Database Engine - Row versioning-based isolation level example](<24_Row_versioning_based_isolation_lev.md>) · [Row versioning-based isolation levels in the Database Engine - Use row versioning-based isolation levels →](<26_Row_versioning_based_isolation_lev.md>) · section 25/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Database administrators control the database-level settings for row versioning by using the `READ_COMMITTED_SNAPSHOT` and `ALLOW_SNAPSHOT_ISOLATION` database options in the `ALTER DATABASE` statement.

When the `READ_COMMITTED_SNAPSHOT` database option is set to `ON`, the mechanisms used to support the option are activated immediately. When setting the `READ_COMMITTED_SNAPSHOT` option, only the connection executing the `ALTER DATABASE` command is allowed in the database. There must be no other open connection in the database until `ALTER DATABASE` is complete. The database doesn't have to be in single-user mode.

The following Transact-SQL statement enables `READ_COMMITTED_SNAPSHOT`:

```sql
ALTER DATABASE AdventureWorks2022 SET READ_COMMITTED_SNAPSHOT ON;
```

When the `ALLOW_SNAPSHOT_ISOLATION` database option is set to `ON`, the instance of the Database Engine doesn't start generating row versions for modified data until all active transactions that have modified data in the database complete. If there are active modification transactions, the Database Engine sets the state of the option to `PENDING_ON`. After all of the modification transactions complete, the state of the option is changed to `ON`. Users can't start a `SNAPSHOT` transaction in the database until the option is `ON`. Similarly, the database passes through a `PENDING_OFF` state when the database administrator sets the `ALLOW_SNAPSHOT_ISOLATION` option to `OFF`.

The following Transact-SQL statement enables `ALLOW_SNAPSHOT_ISOLATION`:

```sql
ALTER DATABASE AdventureWorks2022 SET ALLOW_SNAPSHOT_ISOLATION ON;
```

The following table lists and describes the states of the `ALLOW_SNAPSHOT_ISOLATION` option. Using `ALTER DATABASE` with the `ALLOW_SNAPSHOT_ISOLATION` option doesn't block users who are currently accessing the database data.

| State of `SNAPSHOT` isolation for current database | Description |
| --- | --- |
| `OFF` | The support for `SNAPSHOT` isolation transactions isn't activated. No `SNAPSHOT` isolation transactions are allowed. |
| `PENDING_ON` | The support for `SNAPSHOT` isolation transactions is in transition state (from `OFF` to `ON`). Open transactions must complete.<br /><br />No `SNAPSHOT` isolation transactions are allowed. |
| `ON` | The support for `SNAPSHOT` isolation transactions is activated.<br /><br />`SNAPSHOT` transactions are allowed. |
| `PENDING_OFF` | The support for `SNAPSHOT` isolation transactions is in transition state (from `ON` to `OFF`).<br /><br />`SNAPSHOT` transactions started after this time can't access this database. Existing `SNAPSHOT` transactions can still access this database. Existing write transactions still use versioning in this database. The state `PENDING_OFF` doesn't become `OFF` until all `SNAPSHOT` transactions that started when the database `SNAPSHOT` isolation state was `ON` finish. |

Use the `sys.databases` catalog view to determine the state of both row versioning database options.

All updates to user tables and some system tables stored in `master` and `msdb` generate row versions.

The `ALLOW_SNAPSHOT_ISOLATION` option is automatically set to `ON` in the `master` and `msdb` databases, and can't be disabled.

Users can't set the `READ_COMMITTED_SNAPSHOT` option to `ON` in `master`, `tempdb`, or `msdb`.

<a id="using-row-versioning-based-isolation-levels"></a>
