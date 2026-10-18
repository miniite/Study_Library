---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/02_Locking_and_row_versioning_basics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Locking and row versioning basics

[← Transaction basics](<01_Transaction_basics.md>) · [Locking in the Database Engine →](<03_Locking_in_the_Database_Engine.md>) · section 2/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine uses the following mechanisms to ensure the integrity of transactions and maintain the consistency of databases when multiple users are accessing data at the same time:

- **Locking**

   Each transaction requests locks of different types on the resources, such as rows, pages, or tables, on which the transaction is dependent. The locks block other transactions from modifying the resources in a way that would cause problems for the transaction requesting the lock. Each transaction frees its locks when it no longer has a dependency on the locked resources.

- **Row versioning**

   When a row versioning based isolation level is used, the Database Engine maintains versions of each row that is modified. Applications can specify that a transaction use the row versions to view data as it existed at the start of the transaction or statement, instead of protecting all reads with locks. By using row versioning, the chance that a read operation blocks other transactions is greatly reduced.

Locking and row versioning prevent users from reading uncommitted data and prevent multiple users from attempting to change the same data at the same time. Without locking or row versioning, queries executed against that data could produce unexpected results by returning data that hasn't yet been committed in the database.

Applications can choose transaction isolation levels, which define the level of protection for the transaction from modifications made by other transactions. Table-level hints can be specified for individual Transact-SQL statements to further tailor the behavior to fit the requirements of the application.

<a id="managing-concurrent-data-access"></a>

### Manage concurrent data access

Users who access a resource at the same time are said to be accessing the resource concurrently. Concurrent data access requires mechanisms to prevent adverse effects when multiple users try to modify resources that other users are actively using.

#### Concurrency effects

Users modifying data can affect other users who are reading or modifying the same data at the same time. These users are said to be accessing the data concurrently. If a database has no concurrency control, users could see the following side effects:

- **Lost updates**

     Lost updates occur when two or more transactions select the same row and then update the row based on the value originally selected. Each transaction is unaware of the other transactions. The last update overwrites updates made by the other transactions, which results in lost data.

     For example, two editors make an electronic copy of the same document. Each editor changes the copy independently and then saves the changed copy thereby overwriting the original document. The editor who saves the changed copy last overwrites the changes made by the other editor. This problem could be avoided if one editor couldn't access the file until the other editor had finished and committed the transaction.

- **Uncommitted dependency (dirty read)**

     Uncommitted dependency occurs when a second transaction reads a row that's being updated by another transaction. The second transaction is reading data that hasn't been committed yet and might be changed by the transaction updating the row.

     For example, an editor is making changes to an electronic document. During the changes, a second editor takes a copy of the document that includes all the changes made so far, and distributes the document to the intended audience. The first editor then decides the changes made so far are wrong and removes the edits and saves the document. The distributed document contains edits that no longer exist and should be treated as if they never existed. This problem could be avoided if no one could read the changed document until the first editor does the final save of modifications and commits the transaction.

- **Inconsistent analysis (nonrepeatable read)**

     Inconsistent analysis occurs when a second transaction accesses the same row several times and reads different data each time. Inconsistent analysis is similar to uncommitted dependency in that another transaction is changing the data that a second transaction is reading. However, in inconsistent analysis, the data read by the second transaction was committed by the transaction that made the change. Also, inconsistent analysis involves multiple reads (two or more) of the same row, and each time the information is changed by another transaction; thus, the term nonrepeatable read.

     For example, an editor reads the same document twice, but between each reading the writer rewrites the document. When the editor reads the document for the second time, it has changed. The original read wasn't repeatable. This problem could be avoided if the writer couldn't change the document until the editor has finished reading it for the last time.

- **Phantom reads**

     A phantom read is a situation that occurs when two identical queries are executed and the set of rows returned by the second query is different. The following example shows how this might occur. Assume the two transactions are executing at the same time. The two `SELECT` statements in the first transaction might return different results because the `INSERT` statement in the second transaction changes the data used by both.

    ```sql
    --Transaction 1
    BEGIN TRAN;

    SELECT ID
    FROM dbo.employee
    WHERE ID > 5 AND ID < 10;

    --The INSERT statement from the second transaction occurs here.

    SELECT ID
    FROM dbo.employee
    WHERE ID > 5 and ID < 10;

    COMMIT;
    ```

    ```sql
    --Transaction 2
    BEGIN TRAN;
    INSERT INTO dbo.employee (Id, Name)
    VALUES(6 ,'New');

    COMMIT;
    ```

- **Missing and double reads caused by row updates**

  - Missing an updated row or seeing an updated row multiple times

    Transactions that are running at the `READ UNCOMMITTED` level (or statements using the `NOLOCK` table hint) don't issue shared locks to prevent other transactions from modifying data read by the current transaction. Transactions that are running at the `READ COMMITTED` level do issue shared locks, but the row or page locks are released after the row is read. In either case, when you're scanning an index, if another user changes the index key column of the row during your read, the row might appear again if the key change moved the row to a position ahead of your scan. Similarly, the row might not be read at all if the key change moved the row to a position in the index that you had already read. To avoid this, use the `SERIALIZABLE` or `HOLDLOCK` hint, or row versioning. For more information, see [Table Hints (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table).

  - Missing one or more rows that weren't the target of update

    When you're using `READ UNCOMMITTED`, if your query reads rows using an allocation order scan (using IAM pages), you might miss rows if another transaction is causing a page split. This doesn't occur when you're using the `READ COMMITTED` isolation level.

#### Types of concurrency

When multiple transactions attempt to modify data in a database at the same time, a system of controls must be implemented so that modifications made by one transaction don't adversely affect those of another transaction. This is called concurrency control.

Concurrency control theory has two classifications for the methods of instituting concurrency control:

- **Pessimistic** concurrency control

     A system of locks prevents transactions from modifying data in a way that affects other transactions. After a transaction performs an action that causes a lock to be applied, other transactions can't perform actions that would conflict with the lock until the owner releases it. This is called pessimistic control because it's typically used in systems where there's high contention for data, where the cost of protecting data with locks is less than the cost of rolling back transactions if concurrency conflicts occur.

- **Optimistic** concurrency control

     In optimistic concurrency control, transactions don't lock data when they read it. However, when a transaction updates data, the system checks to see if another transaction changed the data after it was read. If another transaction updated the data, an error is raised. Typically, the transaction receiving the error rolls back and starts over. This is called optimistic because it's typically used in systems where there's low contention for data, and where the cost of occasionally rolling back a transaction is lower than the cost of locking data when read.

The Database Engine supports both concurrency control methods. Users specify the type of concurrency control by selecting transaction isolation levels for connections or concurrency options on cursors. These attributes can be defined using Transact-SQL statements, or through the properties and attributes of database application programming interfaces (APIs) such as ADO, ADO.NET, OLE DB, and ODBC.

#### Isolation levels in the Database Engine

Transactions specify an isolation level that defines the degree to which one transaction must be isolated from the resource or data modifications made by other transactions. Isolation levels are described in terms of which concurrency side-effects, such as dirty reads or phantom reads, are allowed.

Transaction isolation levels control:

- Whether locks are acquired when data is read, and what type of locks are requested.
- How long the read locks are held.
- Whether a read operation referencing rows modified by another transaction:
  - Blocks until the exclusive lock on the row is freed.
  - Retrieves the committed version of the row that existed at the time the statement or transaction started.
  - Reads the uncommitted data modification.

> **Important**
> Choosing a transaction isolation level doesn't affect the locks acquired to protect data modifications. A transaction always holds an exclusive lock to perform data modification, and holds that lock until the transaction completes, regardless of the isolation level set for that transaction. For read operations, transaction isolation levels primarily define the level of protection from the effects of modifications made by other transactions.

A lower isolation level increases the ability of many transactions to access data at the same time, but also increases the number of concurrency effects (such as dirty reads or lost updates) transactions might encounter. Conversely, a higher isolation level reduces the types of concurrency effects that transactions might encounter, but requires more system resources and increases the chances that one transaction blocks another. Choosing the appropriate isolation level depends on balancing the data integrity requirements of the application against the overhead of each isolation level. The highest isolation level, `SERIALIZABLE`, guarantees that a transaction retrieves exactly the same data every time it repeats a read operation, but it does this by performing a level of locking that's likely to affect other transactions in multi-user systems. The lowest isolation level, `READ UNCOMMITTED`, might retrieve data that has been modified but not committed by other transactions. All of the concurrency side effects can happen in `READ UNCOMMITTED`, but there's no read locking or versioning, so overhead is minimized.

##### Database Engine isolation levels

The ISO standard defines the following isolation levels, all of which are supported by the Database Engine:

| Isolation Level | Definition |
| --- | --- |
| `READ UNCOMMITTED` | The lowest isolation level where transactions are isolated only enough to ensure that physically inconsistent data isn't read. In this level, dirty reads are allowed, so one transaction might see not-yet-committed changes made by other transactions. |
| `READ COMMITTED` | Allows a transaction to read data previously read (not modified) by another transaction without waiting for the first transaction to complete. The Database Engine keeps write locks (acquired on selected data) until the end of the transaction, but read locks are released as soon as the read operation is performed. This is the Database Engine default level. |
| `REPEATABLE READ` | The Database Engine keeps read and write locks that are acquired on selected data until the end of the transaction. However, because range-locks aren't managed, phantom reads can occur. |
| `SERIALIZABLE` | The highest level where transactions are completely isolated from one another. The Database Engine keeps read and write locks acquired on selected data until the end of the transaction. Range-locks are acquired when a SELECT operation uses a range WHERE clause to avoid phantom reads.<br /><br />**Note:** DDL operations and transactions on replicated tables might fail when the `SERIALIZABLE` isolation level is requested. This is because replication queries use hints that might be incompatible with the `SERIALIZABLE` isolation level. |

The Database Engine also supports two additional transaction isolation levels that use row versioning. One is an implementation of `READ COMMITTED` isolation level, and one is the `SNAPSHOT` transaction isolation level.

| Row Versioning Isolation Level | Definition |
| --- | --- |
| `Read Committed Snapshot (RCSI)` | When the `READ_COMMITTED_SNAPSHOT` database option is set `ON`, which is the default setting in Azure SQL Database, the `READ COMMITTED` isolation level uses row versioning to provide statement-level read consistency. Read operations require only the schema stability (`Sch-S`) table level locks and no page or row locks. That is, the Database Engine uses row versioning to present each statement with a transactionally consistent snapshot of the data as it existed at the start of the statement. Locks aren't used to protect the data from updates by other transactions. A user-defined function can return data that was committed after the time the statement containing the UDF began.<br /><br />When the `READ_COMMITTED_SNAPSHOT` database option is set `OFF`, which is the default setting in SQL Server and Azure SQL Managed Instance, `READ COMMITTED` isolation uses shared locks to prevent other transactions from modifying rows while the current transaction is running a read operation. The shared locks also block the statement from reading rows modified by other transactions until the other transaction is completed. Both implementations meet the ISO definition of `READ COMMITTED` isolation. |
| `SNAPSHOT` | The snapshot isolation level uses row versioning to provide transaction-level read consistency. Read operations acquire no page or row locks; only the schema stability (`Sch-S`) table locks are acquired. When reading rows modified by another transaction, read operations retrieve the version of the row that existed when the transaction started. You can only use `SNAPSHOT` isolation when the `ALLOW_SNAPSHOT_ISOLATION` database option is set to `ON`. By default, this option is set to `OFF` for user databases in SQL Server and Azure SQL Managed Instance, and set to `ON` for databases in Azure SQL Database.<br /><br />**Note:** The Database Engine doesn't support versioning of metadata. For this reason, there are restrictions on what DDL operations can be performed in an explicit transaction that's running under snapshot isolation. The following DDL statements aren't permitted under snapshot isolation after a `BEGIN TRANSACTION` statement: `ALTER TABLE`, `CREATE INDEX`, `CREATE XML INDEX`, `ALTER INDEX`, `DROP INDEX`, `DBCC REINDEX`, `ALTER PARTITION FUNCTION`, `ALTER PARTITION SCHEME`, or any common language runtime (CLR) DDL statement. These statements are permitted when you're using snapshot isolation within implicit transactions. An implicit transaction, by definition, is a single statement that makes it possible to enforce the semantics of snapshot isolation, even with DDL statements. Violations of this principle can cause error 3961: `Snapshot isolation transaction failed in database '%.*ls' because the object accessed by the statement has been modified by a DDL statement in another concurrent transaction since the start of this transaction. It is not allowed because the metadata is not versioned. A concurrent update to metadata could lead to inconsistency if mixed with snapshot isolation.` |

The following table shows the concurrency side effects enabled by the different isolation levels.

| Isolation level | Dirty read | Nonrepeatable read | Phantom |
| --- | --- | --- | --- |
| `READ UNCOMMITTED` | Yes | Yes | Yes |
| `READ COMMITTED` | No | Yes | Yes |
| `REPEATABLE READ` | No | No | Yes |
| `SNAPSHOT` | No | No | No |
| `SERIALIZABLE` | No | No | No |

For more information about the specific types of locking or row versioning controlled by each transaction isolation level, see [SET TRANSACTION ISOLATION LEVEL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql).

Transaction isolation levels can be set using Transact-SQL or through a database API.

**Transact-SQL**  
Transact-SQL scripts use the `SET TRANSACTION ISOLATION LEVEL` statement.

**ADO**  
ADO applications set the `IsolationLevel` property of the `Connection` object to `adXactReadUncommitted`, `adXactReadCommitted`, `adXactRepeatableRead`, or `adXactReadSerializable`.

**ADO.NET**  
ADO.NET applications using the `Microsoft.Data.SqlClient` or `System.Data.SqlClient` managed namespace can call the `SqlConnection.BeginTransaction` method and set the `IsolationLevel` option to `Unspecified`, `Chaos`, `ReadUncommitted`, `ReadCommitted`, `RepeatableRead`, `Serializable`, or `Snapshot`.

**OLE DB**  
When starting a transaction, applications using OLE DB call `ITransactionLocal::StartTransaction` with `isoLevel` set to `ISOLATIONLEVEL_READUNCOMMITTED`, `ISOLATIONLEVEL_READCOMMITTED`, `ISOLATIONLEVEL_REPEATABLEREAD`, `ISOLATIONLEVEL_SNAPSHOT`, or `ISOLATIONLEVEL_SERIALIZABLE`.

When specifying the transaction isolation level in autocommit mode, OLE DB applications can set the `DBPROPSET_SESSION` property `DBPROP_SESS_AUTOCOMMITISOLEVELS` to `DBPROPVAL_TI_CHAOS`, `DBPROPVAL_TI_READUNCOMMITTED`, `DBPROPVAL_TI_BROWSE`, `DBPROPVAL_TI_CURSORSTABILITY`, `DBPROPVAL_TI_READCOMMITTED`, `DBPROPVAL_TI_REPEATABLEREAD`, `DBPROPVAL_TI_SERIALIZABLE`, `DBPROPVAL_TI_ISOLATED`, or `DBPROPVAL_TI_SNAPSHOT`.

**ODBC**  
ODBC applications call `SQLSetConnectAttr` with `Attribute` set to `SQL_ATTR_TXN_ISOLATION` and `ValuePtr` set to `SQL_TXN_READ_UNCOMMITTED`, `SQL_TXN_READ_COMMITTED`, `SQL_TXN_REPEATABLE_READ`, or `SQL_TXN_SERIALIZABLE`.

For snapshot transactions, applications call `SQLSetConnectAttr` with Attribute set to `SQL_COPT_SS_TXN_ISOLATION` and `ValuePtr` set to `SQL_TXN_SS_SNAPSHOT`. A snapshot transaction can be retrieved using either `SQL_COPT_SS_TXN_ISOLATION` or `SQL_ATTR_TXN_ISOLATION`.

<a id="lock_engine"></a>
