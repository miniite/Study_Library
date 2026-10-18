---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/30_Advanced_transaction_information_C"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Advanced transaction information - Code efficient transactions

[← Advanced transaction information - Use bound sessions](<29_Advanced_transaction_information_U.md>) · [Advanced transaction information - Manage long-running transactions →](<31_Advanced_transaction_information_M.md>) · section 30/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

It's important to keep transactions as short as possible. When a transaction is started, a database management system (DBMS) must hold many resources until the end of the transaction to protect the atomicity, consistency, isolation, and durability (ACID) properties of the transaction. If data is modified, the modified rows must be protected with exclusive locks that prevent any other transaction from reading the rows, and exclusive locks must be held until the transaction is committed or rolled back. Depending on transaction isolation level settings, `SELECT` statements might acquire locks that must be held until the transaction is committed or rolled back. Especially in systems with many users, transactions must be kept as short as possible to reduce locking contention for resources between concurrent connections. Long-running, inefficient transactions might not be a problem with small numbers of users, but they're highly problematic in a system with thousands of users. Beginning with SQL Server 2014 (12.x), the Database Engine supports delayed durable transactions. Delayed durable transactions might improve scalability and performance, but they don't guarantee durability. For more information, see [Control Transaction Durability](https://learn.microsoft.com/en-us/sql/relational-databases/logs/control-transaction-durability).

<a id="guidelines"></a>

#### Code guidelines

These are the guidelines for coding efficient transactions:

- Don't require input from users during a transaction.
    Get all required input from users before a transaction is started. If additional user input is required during a transaction, roll back the current transaction and restart the transaction after the user input is supplied. Even if users respond immediately, human reaction times are vastly slower than computer speeds. All resources held by the transaction are held for an extremely long time, which has the potential to cause blocking problems. If users don't respond, the transaction remains active, locking critical resources until they respond, which might not happen for several minutes or even hours.

- Don't open a transaction while browsing through data, if at all possible.
    Transactions shouldn't be started until all preliminary data analysis has been completed.

- Keep the transaction as short as possible.
    After you know the modifications that have to be made, start a transaction, execute the modification statements, and then immediately commit or roll back. Don't open the transaction before it's required.

- To reduce blocking, consider using a row versioning-based isolation level for read-only queries.

- Make intelligent use of lower transaction isolation levels.
    Many applications can be coded to use the `READ COMMITTED` transaction isolation level. Few transactions require the `SERIALIZABLE` transaction isolation level.

- Make intelligent use of optimistic concurrency options.
    In a system with a low probability of concurrent updates, the overhead of dealing with an occasional "somebody else changed your data after you read it" error can be much lower than the overhead of always locking rows as they're read.

- Access the least amount of data possible while in a transaction.
    This lessens the number of locked rows, thereby reducing contention between transactions.

- Avoid pessimistic locking hints such as `HOLDLOCK` whenever possible.
    Hints like `HOLDLOCK` or `SERIALIZABLE` isolation level can cause processes to wait even on shared locks and reduce concurrency.

- Avoid using implicit transactions when possible.
    Implicit transactions can introduce unpredictable behavior due to their nature. See [Implicit Transactions and concurrency problems](#implicit-transactions-and-avoiding-concurrency-and-resource-problems).

#### Implicit transactions and avoiding concurrency and resource problems

To prevent concurrency and resource problems, manage implicit transactions carefully. When using implicit transactions, the next Transact-SQL statement after `COMMIT` or `ROLLBACK` automatically starts a new transaction. This can cause a new transaction to be opened while the application browses through data, or even when it requires input from the user. After completing the last transaction required to protect data modifications, turn off implicit transactions until a transaction is once again required to protect data modifications. This process lets the Database Engine use autocommit mode while the application is browsing data and getting input from the user.

In addition, when the `SNAPSHOT` isolation level is enabled, although a new transaction won't hold locks, a long-running transaction will prevent the old versions from being removed from the version store.

<a id="managing-long-running-transactions"></a>
