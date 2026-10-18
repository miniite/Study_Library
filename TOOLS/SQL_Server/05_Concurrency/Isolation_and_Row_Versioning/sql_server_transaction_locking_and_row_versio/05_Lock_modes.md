---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/05_Lock_modes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Lock modes

[← Lock granularity and hierarchies](<04_Lock_granularity_and_hierarchies.md>) · [Lock compatibility →](<06_Lock_compatibility.md>) · section 5/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine locks resources using different lock modes that determine how the resources can be accessed by concurrent transactions.

The following table shows the resource lock modes that the Database Engine uses.

| Lock mode | Description |
| --- | --- |
| **Shared (`S`)** | Used for read operations that don't change or update data, such as a `SELECT` statement. |
| **Update (`U`)** | Used on resources that can be updated. Prevents a common form of deadlock that occurs when multiple sessions are reading, locking, and potentially updating resources later. |
| **Exclusive (`X`)** | Used for data-modification operations, such as `INSERT`, `UPDATE`, or `DELETE`. Ensures that multiple updates can't be made to the same resource at the same time. |
| **Intent** | Used to establish a lock hierarchy. The types of intent locks are: intent shared (`IS`), intent exclusive (`IX`), and shared with intent exclusive (`SIX`). |
| **Schema** | Used when an operation dependent on the schema of a table is executing. The types of schema locks are: schema modification (`Sch-M`) and schema stability (`Sch-S`). |
| **Bulk Update (`BU`)** | Used when bulk copying data into a table with the `TABLOCK` hint. |
| **Key-range** | Protects the range of rows read by a query when using the `SERIALIZABLE` transaction isolation level. Ensures that other transactions can't insert rows that would qualify for the queries of the `SERIALIZABLE` transaction if the queries were run again. |

<a id="shared"></a>

### Shared locks

Shared (`S`) locks allow concurrent transactions to read a resource under pessimistic concurrency control. No other transactions can modify the data while shared (`S`) locks exist on the resource. Shared (`S`) locks on a resource are released as soon as the read operation completes, unless the transaction isolation level is set to `REPEATABLE READ` or higher, or a locking hint is used to retain the shared (`S`) locks for the duration of the transaction.

<a id="update"></a>

### Update locks

The Database Engine places update (`U`) locks as it prepares to execute an update. `U` locks are compatible with `S` locks, but only one transaction can hold a `U` lock at a time on a given resource. This is key - many concurrent transactions can hold `S` locks, but only one transaction can hold a `U` lock on a resource. Update (`U`) locks are eventually upgraded to exclusive (`X`) locks to update a row.

Update (`U`) locks can also be taken by statements other than `UPDATE`, when the [UPDLOCK table hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table) is specified in the statement.

- Some applications use the "select a row, then update the row" pattern, where the read and write are explicitly separated within the transaction. In this case, if the isolation level is `REPEATABLE READ` or `SERIALIZABLE`, concurrent updates might cause a deadlock, as follows: 

  A transaction reads data, acquiring a shared (`S`) lock on the resource, and then modifies the data, which requires lock conversion to an exclusive (`X`) lock. If two transactions acquire shared (`S`) locks on a resource and then attempt to update data concurrently, one transaction attempts the lock conversion to an exclusive (`X`) lock. The shared-to-exclusive lock conversion must wait because the exclusive (`X`) lock for one transaction isn't compatible with the shared (`S`) lock of the other transaction; a lock wait occurs. The second transaction attempts to acquire an exclusive (`X`) lock for its update. Because both transactions are converting to exclusive (`X`) locks, and they're each waiting for the other transaction to release its shared (`S`) lock, a deadlock occurs.

  In the default `READ COMMITTED` isolation level, `S` locks are short duration, released as soon as they're used. While the deadlock described above is still possible, it's much less likely with  short duration locks.

  To avoid this type of deadlock, applications can follow a "select a row with `UPDLOCK` hint, then update the row" pattern.

- If the `UPDLOCK` hint is used in a write when `SNAPSHOT` isolation is in use, the transaction must have access to the latest version of the row. If the latest version is no longer visible, it's possible to receive `Msg 3960, Level 16, State 2 Snapshot isolation transaction aborted due to update conflict`. For an example, see [Work with snapshot isolation](#a-work-with-snapshot-isolation).

<a id="exclusive"></a>

### Exclusive locks

Exclusive (`X`) locks prevent access to a resource by concurrent transactions. With an exclusive (`X`) lock, no other transactions can modify the data protected by the lock; read operations can take place only with the use of the `NOLOCK` hint or the `READ UNCOMMITTED` isolation level.

Data modification statements, such as `INSERT`, `UPDATE`, and `DELETE` combine both read and modification operations. The statement first performs read operations to acquire data before performing the required modification operations. Data modification statements, therefore, typically request both shared locks and exclusive locks. For example, an `UPDATE` statement might modify rows in one table based on a join with another table. In this case, the `UPDATE` statement requests shared locks on the rows read in the join table in addition to requesting exclusive locks on the updated rows.

<a id="intent"></a>

### Intent locks

The Database Engine uses intent locks to protect placing a shared (`S`) lock or exclusive (`X`) lock on a resource lower in the lock hierarchy. Intent locks are named "intent locks" because they're acquired before a lock at the lower level and, therefore, signal intent to place locks at a lower level.

Intent locks serve two purposes:

- To prevent other transactions from modifying the higher-level resource in a way that would invalidate the lock at the lower level.
- To improve the efficiency of the Database Engine in detecting lock conflicts at the higher level of granularity.

For example, a shared intent lock is requested at the table level before shared (`S`) locks are requested on pages or rows within that table. Setting an intent lock at the table level prevents another transaction from subsequently acquiring an exclusive (`X`) lock on the table containing that page. Intent locks improve performance because the Database Engine examines intent locks only at the table level to determine if a transaction can safely acquire a lock on that table. This removes the requirement to examine every row or page lock on the table to determine if a transaction can lock the entire table.

<a id="lock_intent_table"></a>

 Intent locks include intent shared (`IS`), intent exclusive (`IX`), and shared with intent exclusive (`SIX`).

| Lock mode | Description |
| --- | --- |
| **Intent shared (`IS`)** | Protects requested or acquired shared locks on some (but not all) resources lower in the hierarchy. |
| **Intent exclusive (`IX`)** | Protects requested or acquired exclusive locks on some (but not all) resources lower in the hierarchy. `IX` is a superset of `IS`, and it also protects requesting shared locks on lower level resources. |
| **Shared with intent exclusive (`SIX`)** | Protects requested or acquired shared locks on all resources lower in the hierarchy and intent exclusive locks on some (but not all) of the lower level resources. Concurrent `IS` locks at the top-level resource are allowed. For example, acquiring a `SIX` lock on a table also acquires intent exclusive locks on the pages being modified and exclusive locks on the modified rows. There can be only one `SIX` lock per resource at one time, preventing updates to the resource made by other transactions, although other transactions can read resources lower in the hierarchy by obtaining `IS` locks at the table level. |
| **Intent update (`IU`)** | Protects requested or acquired update locks on all resources lower in the hierarchy. `IU` locks are used only on page resources. `IU` locks are converted to `IX` locks if an update operation takes place. |
| **Shared intent update (`SIU`)** | A combination of `S` and `IU` locks, as a result of acquiring these locks separately and simultaneously holding both locks. For example, a transaction executes a query with the `PAGLOCK` hint and then executes an update operation. The query with the `PAGLOCK` hint acquires the `S` lock, and the update operation acquires the `IU` lock. |
| **Update intent exclusive (`UIX`)** | A combination of `U` and `IX` locks, as a result of acquiring these locks separately and simultaneously holding both locks. |

<a id="schema"></a>

### Schema locks

The Database Engine uses schema modification (`Sch-M`) locks during a table data definition language (DDL) operation, such as adding a column or dropping a table. During the time that it's held, the `Sch-M` lock prevents concurrent access to the table. This means the `Sch-M` lock blocks all outside operations until the lock is released.

Some data manipulation language (DML) operations, such as table truncation, use `Sch-M` locks to prevent access to affected tables by concurrent operations.

The Database Engine uses schema stability (`Sch-S`) locks when compiling and executing queries. `Sch-S` locks don't block any transactional locks, including exclusive (`X`) locks. Therefore, other transactions, including those with `X` locks on a table, continue to run while a query is being compiled. However, concurrent DDL operations, and concurrent DML operations that acquire `Sch-M` locks, are blocked by the `Sch-S` locks.

<a id="bulk_update"></a>

### Bulk update locks

Bulk update (`BU`) locks allow multiple threads to bulk load data concurrently into the same table while preventing other processes that aren't bulk loading data from accessing the table. The Database Engine uses bulk update (`BU`) locks when both of the following conditions are true.

- You use the Transact-SQL `BULK INSERT` statement, or the `OPENROWSET(BULK)` function, or you use one of the Bulk Insert API commands such as .NET `SqlBulkCopy`, OLEDB Fast Load APIs, or the ODBC Bulk Copy APIs to bulk copy data into a table.
- The `TABLOCK` hint is specified or the `table lock on bulk load` table option is set using [sp_tableoption](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_tableoption_transact_sql/_index.md>).

> **Tip**
> Unlike the BULK INSERT statement, which holds a less restrictive Bulk Update (`BU`) lock, `INSERT INTO...SELECT` with the `TABLOCK` hint holds an intent exclusive (`IX`) lock on the table. This means that you can't insert rows using parallel insert operations.

<a id="key_range"></a>

### Key-range locks

Key-range locks protect a range of rows implicitly included in a record set being read by a Transact-SQL statement while using the `SERIALIZABLE` transaction isolation level. Key-range locking prevents phantom reads. By protecting the ranges of keys between rows, it also prevents phantom insertions or deletions into a record set accessed by a transaction.

<a id="lock_compatibility"></a>
