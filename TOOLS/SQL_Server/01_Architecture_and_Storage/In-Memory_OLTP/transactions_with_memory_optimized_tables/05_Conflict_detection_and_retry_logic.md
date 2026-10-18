---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transactions_with_memory_optimized_tables/05_Conflict_detection_and_retry_logic"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions with memory-optimized tables - Conflict detection and retry logic

[← Transaction phases and lifetime](<04_Transaction_phases_and_lifetime.md>) · [Cross-container transaction →](<06_Cross_container_transaction.md>) · section 5/6 of [Transactions with memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about transactions for memory-optimized tables and natively compiled stored procedures and how they differ from transactions for disk-based tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Two kinds of transaction-related error conditions can cause a transaction to fail and roll back. In most cases, you need to retry the transaction after such a failure, similar to when a deadlock occurs.

- **Conflicts between concurrent transactions**. These conflicts, including update conflicts and validation failures, can happen because of transaction isolation level violations or constraint violations.

- **Dependency failures**. These failures result from transactions that you depend on failing to commit, or from the number of dependencies growing too large.

The following error conditions can cause transactions to fail when they access memory-optimized tables.

| Error code | Description | Cause |
| --- | --- | --- |
| `41302` | Attempted to update a row that was updated in a different transaction since the start of the present transaction. | This error condition occurs if two concurrent transactions attempt to update or delete the same row at the same time. One of the two transactions receives this error message and needs to be retried. |
| `41305` | Repeatable read validation failure. A row read from a memory-optimized table this transaction has been updated by another transaction that committed before the commit of this transaction. | This error can occur when using `REPEATABLE READ` or `SERIALIZABLE` isolation, and also if the actions of a concurrent transaction cause violation of a `FOREIGN KEY` constraint.<br /><br />Such concurrent violation of foreign key constraints is rare, and typically indicates an issue with the application logic or with data entry. However, the error can also occur if there's no index on the columns involved with the `FOREIGN KEY` constraint. Therefore, always create an index on foreign key columns in a memory-optimized table.<br /><br />For more detailed considerations about validation failures caused by foreign key violations, see [Considerations around validation errors 41305 and 41325 on memory optimized tables with foreign keys](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/considerations-around-validation-errors-41305-and-41325-on-memory-optimized-tables-with-foreign-keys) by the SQL Server Customer Advisory Team. |
| `41325` | Serializable validation failure. A new row was inserted into a range that was scanned earlier by the present transaction. We call this a phantom row. | This error can occur when using `SERIALIZABLE` isolation, and also if the actions of a concurrent transaction cause violation of a `PRIMARY KEY`, `UNIQUE`, or `FOREIGN KEY` constraint.<br /><br />Such concurrent constraint violation is rare, and typically indicates an issue with the application logic or data entry. However, similar to repeatable read validation failures, this error can also occur if there's a `FOREIGN KEY` constraint with no index on the columns involved. |
| `41301` | Dependency failure: a dependency was taken on another transaction that later failed to commit. | This transaction (`Tx1`) took a dependency on another transaction (`Tx2`) while that transaction (`Tx2`) was in its validation or commit processing phase, by reading data that was written by `Tx2`. `Tx2` then failed to commit. The most common causes for `Tx2` to fail to commit are repeatable read (41305) and serializable (41325) validation failures. A less common cause is log IO failure. |
| `41823` and `41840` | Quota for user data in memory-optimized tables and table variables was reached. | Error 41823 applies to SQL Server Express, Web, and Standard editions, and single databases in Azure SQL Database. Error 41840 applies to elastic pools in Azure SQL Database.<br /><br />In most cases, these errors indicate that the maximum user data size was reached. To resolve the error, delete data from memory-optimized tables. However, rare cases exist where this error is transient. Retry when first encountering these errors.<br /><br />Like the other errors in this list, errors 41823 and 41840 cause the active transaction to abort. |
| `41839` | Transaction exceeded the maximum number of commit dependencies. | There's a limit on the number of transactions a given transaction (`Tx1`) can depend on. Those transactions are the outgoing dependencies. In addition, there's a limit on the number of transactions that can depend on a given transaction (`Tx1`). These transactions are the incoming dependencies. The limit for both is 8.<br /><br />The most common case for this failure is where a large number of read transactions access data written by a single write transaction. The likelihood of hitting this condition increases if the read transactions all perform large scans of the same data and if validation or commit processing of the write transaction takes long. For example, the write transaction performs large scans under serializable isolation (which increases the length of the validation phase) or the transaction log is placed on a slow log IO device (which increases the length of commit processing). If the read transactions perform large scans and they're expected to access only few rows, an index might be missing. Similarly, if the write transaction uses serializable isolation and is performing large scans but is expected to access only few rows, this condition also indicates a missing index.<br /><br />You can lift the limit on number of commit dependencies by using trace flag `9926`. Use this trace flag only if you're still hitting this error condition after confirming that there are no missing indexes, as it could mask these issues in the above-mentioned cases. Another caution is that complex dependency graphs, where each transaction has a large number of incoming and outgoing dependencies, and individual transactions have many layers of dependencies, can lead to inefficiencies in the system.<br /><br />**Applies to**: SQL Server 2016 (13.x). Later versions of SQL Server and Azure SQL Database don't have a limit on the number of commit dependencies. |

### Retry logic

When a transaction fails due to any of the previously mentioned conditions, retry the transaction.

You can implement retry logic on the client or server side. Implement retry logic on the client side for better efficiency. This approach also helps you handle result sets returned by the transaction before the failure occurs.

#### Retry T-SQL code example

Use server-side retry logic with T-SQL only for transactions that don't return result sets to the client. Otherwise, retries can potentially return extra result sets to the client.

The following interpreted T-SQL script shows what retry logic can look like for errors associated with transaction conflicts involving memory-optimized tables.

```sql
-- Retry logic, in Transact-SQL.
DROP PROCEDURE If Exists usp_update_salesorder_dates;
GO

CREATE PROCEDURE usp_update_salesorder_dates
AS
BEGIN
    DECLARE @retry AS INT = 10;

    WHILE (@retry > 0)
    BEGIN

        BEGIN TRY
            BEGIN TRANSACTION;

            UPDATE dbo.SalesOrder_mo WITH (SNAPSHOT)
            SET OrderDate = GETUTCDATE()
            WHERE CustomerId = 42;

            UPDATE dbo.SalesOrder_mo WITH (SNAPSHOT)
            SET OrderDate = GETUTCDATE()
            WHERE CustomerId = 43;

            COMMIT TRANSACTION;

            SET @retry = 0; -- Stops the loop.
        END TRY

        BEGIN CATCH
            SET @retry - = 1;

            IF (@retry > 0
                AND ERROR_NUMBER() IN (41302, 41305, 41325, 41301, 41823, 41840, 41839, 1205))
                BEGIN
                    IF XACT_STATE() = -1
                        ROLLBACK TRANSACTION;

                    WAITFOR DELAY '00:00:00.001';
                END
            ELSE
                BEGIN
                    PRINT 'Suffered an error for which Retry is inappropriate.';
                    THROW;
                END
        END CATCH

    END -- While loop
END
GO

-- EXECUTE usp_update_salesorder_dates;
```
