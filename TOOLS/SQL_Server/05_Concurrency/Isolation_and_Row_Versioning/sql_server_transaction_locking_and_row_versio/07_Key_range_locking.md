---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/07_Key_range_locking"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Key-range locking

[← Lock compatibility](<06_Lock_compatibility.md>) · [Lock escalation →](<08_Lock_escalation.md>) · section 7/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Key-range locks protect a range of rows implicitly included in a record set being read by a Transact-SQL statement while using the `SERIALIZABLE` transaction isolation level. The `SERIALIZABLE` isolation level requires that any query executed during a transaction must obtain the same set of rows every time it's executed during the transaction. A key range lock satisfies this requirement by preventing other transactions from inserting new rows whose keys would fall in the range of keys read by the `SERIALIZABLE` transaction.

Key-range locking prevents phantom reads. By protecting the ranges of keys between rows, it also prevents phantom insertions into a set of records accessed by a transaction.

A key-range lock is placed on an index, specifying a beginning and ending key value. This lock blocks any attempt to insert, update, or delete any row with a key value that falls in the range because those operations would first have to acquire a lock on the index. For example, a `SERIALIZABLE` transaction could issue a `SELECT` statement that reads all rows whose key values match the condition `BETWEEN 'AAA' AND 'CZZ'`. A key-range lock on the key values in the range from **'**AAA**'** to **'**CZZ**'** prevents other transactions from inserting rows with key values anywhere in that range, such as **'**ADG**'**, **'**BBD**'**, or **'**CAL**'**.

<a id="key_range_modes"></a>

### Key-range lock modes

Key-range locks include both a range and a row component specified in range-row format:

- Range represents the lock mode protecting the range between two consecutive index entries.
- Row represents the lock mode protecting the index entry.
- Mode represents the combined lock mode used. Key-range lock modes consist of two parts. The first represents the type of lock used to lock the index range (Range*T*) and the second represents the lock type used to lock a specific key (*K*). The two parts are connected with a hyphen (-), such as Range*T*-*K*.

| Range | Row | Mode | Description |
| --- | --- | --- | --- |
| `RangeS` | `S` | `RangeS-S` | Shared range, shared resource lock; `SERIALIZABLE` range scan. |
| `RangeS` | `U` | `RangeS-U` | Shared range, update resource lock; `SERIALIZABLE` update scan. |
| `RangeI` | `Null` | `RangeI-N` | Insert range, null resource lock; used to test ranges before inserting a new key into an index. |
| `RangeX` | `X` | `RangeX-X` | Exclusive range, exclusive resource lock; used when updating a key in a range. |

> **Note**
> The internal `Null` lock mode is compatible with all other lock modes.

Key-range lock modes have a compatibility matrix that shows which locks are compatible with other locks obtained on overlapping keys and ranges.

| Existing granted mode | `S` | `U` | `X` | `RangeS-S` | `RangeS-U` | `RangeI-N` | `RangeX-X` |
| --- | --- | --- | --- | --- | --- | --- | --- |
|**Requested mode**  
| **Shared (`S`)** | Yes | Yes | No | Yes | Yes | Yes | No |
| **Update (`U`)** | Yes | No | No | Yes | No | Yes | No |
| **Exclusive (`X`)** | No | No | No | No | No | Yes | No |
| **`RangeS-S`** | Yes | Yes | No | Yes | Yes | No | No |
| **`RangeS-U`** | Yes | No | No | Yes | No | No | No |
| **`RangeI-N`** | Yes | Yes | Yes | No | No | Yes | No |
| **`RangeX-X`** | No | No | No | No | No | No | No |

<a id="lock_conversion"></a>

### Conversion locks

Conversion locks are created when a key-range lock overlaps another lock.

| Lock 1 | Lock 2 | Conversion lock |
| --- | --- | --- |
| `S` | `RangeI-N` | `RangeI-S` |
| `U` | `RangeI-N` | `RangeI-U` |
| `X` | `RangeI-N` | `RangeI-X` |
| `RangeI-N` | `RangeS-S` | `RangeX-S` |
| `RangeI-N` | `RangeS-U` | `RangeX-U` |

Conversion locks can be observed for a short period of time under different complex circumstances, sometimes while running concurrent processes.

### Serializable range scan, singleton fetch, delete, and insert

Key-range locking ensures that the following operations are serializable:

- Range scan query
- Singleton fetch of nonexistent row
- Delete operation
- Insert operation

Before key-range locking can occur, the following conditions must be satisfied:

- The transaction-isolation level must be set to `SERIALIZABLE`.
- The query processor must use an index to implement the range filter predicate. For example, the `WHERE` clause in a `SELECT` statement could establish a range condition with this predicate: `ColumnX BETWEEN N'AAA' AND N'CZZ'`. A key-range lock can only be acquired if `ColumnX` is covered by an index key.

### Examples

The following table and index are used as a basis for the key-range locking examples that follow.

![A diagram of a sample of a Btree.](<../../../_media/sql_server_btree_185b3c.png>)

#### Range scan query

To ensure a range scan query is serializable, the same query should return the same results each time it's executed within the same transaction. New rows must not be inserted within the range scan query by other transactions; otherwise, these become phantom inserts. For example, the following query uses the table and index in the previous illustration:

```sql
SELECT name
FROM mytable
WHERE name BETWEEN 'A' AND 'C';
```

Key-range locks are placed on the index entries corresponding to the range of rows where the name is between the values `Adam` and `Dale`, preventing new rows qualifying in the previous query from being added or deleted. Although the first name in this range is `Adam`, the `RangeS-S` mode key-range lock on this index entry ensures that no new names beginning with the letter `A` can be added before `Adam`, such as `Abigail`. Similarly, the `RangeS-S` key-range lock on the index entry for `Dale` ensures that no new names beginning with the letter `C` can be added after `Carlos`, such as `Clive`.

> **Note**
> The number of `RangeS-S` locks held is *n*+1, where *n* is the number of rows that satisfy the query.

#### Singleton fetch of nonexistent data

If a query within a transaction attempts to select a row that doesn't exist, issuing the query at a later point within the same transaction has to return the same result. No other transaction can be allowed to insert that nonexistent row. For example, given this query:

```sql
SELECT name
FROM mytable
WHERE name = 'Bill';
```

A key-range lock is placed on the index entry corresponding to the name range from `Ben` to `Bing` because the name `Bill` would be inserted between these two adjacent index entries. The `RangeS-S` mode key-range lock is placed on the index entry `Bing`. This prevents any other transaction from inserting values, such as `Bill`, between the index entries `Ben` and `Bing`.

<a id="delete-operation"></a>

#### Delete operation without optimized locking

When deleting a row within a transaction, the range the row falls into doesn't have to be locked for the duration of the transaction performing the delete operation. Locking the deleted key value until the end of the transaction is sufficient to maintain serializability. For example, given this `DELETE` statement:

```sql
DELETE mytable
WHERE name = 'Bob';
```

An exclusive (`X`) lock is placed on the index entry corresponding to the name `Bob`. Other transactions can insert or delete values before or after the row with the value `Bob` that's being deleted. However, any transaction that attempts to read, insert, or delete rows matching the value `Bob` is blocked until the deleting transaction either commits or rolls back. (The `READ_COMMITTED_SNAPSHOT` database option and the `SNAPSHOT` isolation level also allow reads from a row-version of the previously committed state.)

Range delete can be executed using three basic lock modes: row, page, or table lock. The row, page, or table locking strategy is decided by Query Optimizer or can be specified by the user through Query Optimizer hints such as `ROWLOCK`, `PAGLOCK`, or `TABLOCK`. When `PAGLOCK` or `TABLOCK` is used, the Database Engine immediately deallocates an index page if all rows are deleted from this page. In contrast, when `ROWLOCK` is used, all deleted rows are marked only as deleted; they're removed from the index page later using a background task.

#### Delete operation with optimized locking

When deleting a row within a transaction, the row and page locks are acquired and released incrementally, and not held for the duration of the transaction. For example, given this DELETE statement:

```sql
DELETE mytable
WHERE name = 'Bob';
```

A TID lock is placed on all the modified rows for the duration of the transaction. A lock is acquired on the TID of the index rows corresponding to the value `Bob`. With optimized locking, page and row locks continue to be acquired for updates, but each page and row lock is released as soon as each row is updated. The TID lock protects the rows from being updated until the transaction is complete. Any transaction that attempts to read, insert, or delete rows with the value `Bob` is blocked until the deleting transaction either commits or rolls back. (The `READ_COMMITTED_SNAPSHOT` database option and the `SNAPSHOT` isolation level also allow reads from a row-version of the previously committed state.)

Otherwise, the locking mechanics of a delete operation are the same as without optimized locking.

<a id="insert-operation"></a>

#### Insert operation without optimized locking

When inserting a row within a transaction, the range the row falls into doesn't have to be locked for the duration of the transaction performing the insert operation. Locking the inserted key value until the end of the transaction is sufficient to maintain serializability. For example, given this INSERT statement:

```sql
INSERT mytable VALUES ('Dan');
```

The `RangeI-N` mode key-range lock is placed on the index row corresponding to the name `David` to test the range. If the lock is granted, a row with the value `Dan` is inserted and an exclusive (`X`) lock is placed on the inserted row. The `RangeI-N` mode key-range lock is necessary only to test the range and isn't held for the duration of the transaction performing the insert operation. Other transactions can insert or delete values before or after the inserted row with the value `Dan`. However, any transaction attempting to read, insert, or delete the row with the value `Dan` is blocked until the inserting transaction either commits or rolls back.

#### Insert operation with optimized locking

When inserting a row within a transaction, the range the row falls into doesn't have to be locked for the duration of the transaction performing the insert operation. Row and page locks are rarely acquired, only when there's an online index rebuild in progress, or when there are concurrent `SERIALIZABLE` transactions. If row and page locks are acquired, they're released quickly and not held for the duration of the transaction. Placing an exclusive TID lock on the inserted key value until the end of the transaction is sufficient to maintain serializability. For example, given this `INSERT` statement:

```sql
INSERT mytable VALUES ('Dan');
```

With optimized locking, a `RangeI-N` lock is only acquired if there at least one transaction that's using the `SERIALIZABLE` isolation level in the instance. The `RangeI-N` mode key-range lock is placed on the index row corresponding to the name `David` to test the range. If the lock is granted, a row with the value `Dan` is inserted and an exclusive (`X`) lock is placed on the inserted row. The `RangeI-N` mode key-range lock is necessary only to test the range and isn't held for the duration of the transaction performing the insert operation. Other transactions can insert or delete values before or after the inserted row with the value `Dan`. However, any transaction attempting to read, insert, or delete the row with the value `Dan` is blocked until the inserting transaction either commits or rolls back.
