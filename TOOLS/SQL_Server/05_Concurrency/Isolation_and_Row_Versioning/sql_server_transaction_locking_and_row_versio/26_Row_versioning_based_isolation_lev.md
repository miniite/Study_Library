---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/26_Row_versioning_based_isolation_lev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Row versioning-based isolation levels in the Database Engine - Use row versioning-based isolation levels

[← Row versioning-based isolation levels in the Database Engine - Enable row versioning-based isolation levels](<25_Row_versioning_based_isolation_lev.md>) · [Customize locking and row versioning →](<27_Customize_locking_and_row_versioni.md>) · section 26/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The row versioning framework is always enabled and is used by multiple features. Besides providing row versioning-based isolation levels, it's used to support modifications made in triggers and multiple active result sets (MARS) sessions, and to support data reads for online index operations.

Row versioning-based isolation levels are enabled at the database level. Any application accessing objects from enabled databases can run queries using the following isolation levels:

- `READ COMMITTED` that uses row versioning by setting the `READ_COMMITTED_SNAPSHOT` database option to `ON` as shown in the following code example:

    ```sql
    ALTER DATABASE AdventureWorks2022 SET READ_COMMITTED_SNAPSHOT ON;
    ```

     When the database is enabled for `READ_COMMITTED_SNAPSHOT`, all queries running under the `READ COMMITTED` isolation level use row versioning, which means that read operations don't block update operations.

- `SNAPSHOT` isolation by setting the `ALLOW_SNAPSHOT_ISOLATION` database option to `ON` as shown in the following code example:

    ```sql
    ALTER DATABASE AdventureWorks2022 SET ALLOW_SNAPSHOT_ISOLATION ON;
    ```

     When using cross-database queries, a transaction running under `SNAPSHOT` isolation can access tables in the database(s) that have the `ALLOW_SNAPSHOT_ISOLATION` database option set to `ON`. To access tables in databases that don't have the `ALLOW_SNAPSHOT_ISOLATION` database option set to `ON`, the isolation level must be changed. For example, the following code example shows a `SELECT` statement that joins two tables while running under a `SNAPSHOT` transaction. One table belongs to a database in which `SNAPSHOT` isolation isn't enabled. When the `SELECT` statement runs under `SNAPSHOT` isolation, it fails to execute successfully.

    ```sql
    SET TRANSACTION ISOLATION LEVEL SNAPSHOT;

    BEGIN TRANSACTION;

    SELECT t1.col5, t2.col5
    FROM Table1 as t1
    INNER JOIN SecondDB.dbo.Table2 as t2
    ON t1.col1 = t2.col2;
    ```

     The following code example shows the same `SELECT` statement that has been modified to change the transaction isolation level to `READ COMMITTED` when accessing a specific table. Because of this change, the `SELECT` statement executes successfully.

    ```sql
    SET TRANSACTION ISOLATION LEVEL SNAPSHOT;

    BEGIN TRANSACTION;

    SELECT t1.col5, t2.col5
    FROM Table1 as t1 WITH (READCOMMITTED)
    INNER JOIN SecondDB.dbo.Table2 as t2
    ON t1.col1 = t2.col2;
    ```

#### Limitations of transactions using row versioning-based isolation levels

Consider the following limitations when working with row versioning-based isolation levels:

- `READ_COMMITTED_SNAPSHOT` can't be enabled in `tempdb`, `msdb`, or `master`.
- Global temp tables are stored in `tempdb`. When accessing global temp tables inside a `SNAPSHOT` transaction, one of the following must happen:
  - Set the `ALLOW_SNAPSHOT_ISOLATION` database option to `ON` in `tempdb`.
  - Use an isolation hint to change the isolation level for the statement.
- `SNAPSHOT` transactions fail when:
  - A database is made read-only after the `SNAPSHOT` transaction starts, but before the `SNAPSHOT` transaction accesses the database.
  - If accessing objects from multiple databases, a database state was changed in such a way that database recovery occurred after a `SNAPSHOT` transaction starts, but before the `SNAPSHOT` transaction accesses the database. For example: the database was set to `OFFLINE` and then to `ONLINE`, database was automatically closed and reopened due to the `AUTO_CLOSE` option set to `ON`, or database was detached and reattached.
- Distributed transactions, including queries in distributed partitioned databases, aren't supported under `SNAPSHOT` isolation.
- The Database Engine doesn't keep multiple versions of system metadata. Data definition language (DDL) statements on tables and other database objects (indexes, views, data types, stored procedures, and common language runtime functions) change metadata. If a DDL statement modifies an object, any concurrent reference to the object under `SNAPSHOT` isolation causes the `SNAPSHOT` transaction to fail. `READ COMMITTED` transactions don't have this limitation when the `READ_COMMITTED_SNAPSHOT` database option is set to `ON`.

     For example, a database administrator executes the following `ALTER INDEX` statement.

    ```sql
    USE AdventureWorks2022;
    GO
    ALTER INDEX AK_Employee_LoginID ON HumanResources.Employee REBUILD;
    GO
    ```

     Any snapshot transaction that's active when the `ALTER INDEX` statement is executed receives an error if it attempts to reference the `HumanResources.Employee` table after the `ALTER INDEX` statement is executed. `READ COMMITTED` transactions using row versioning aren't affected.

    > **Note**
    > `BULK INSERT` operations might cause changes to target table metadata (for example, when disabling constraint checks). When this happens, concurrent `SNAPSHOT` isolation transactions accessing bulk inserted tables fail.

<a id="customizing-locking-and-row-versioning"></a>
