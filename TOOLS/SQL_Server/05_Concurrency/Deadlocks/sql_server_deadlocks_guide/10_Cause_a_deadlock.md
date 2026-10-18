---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide/10_Cause_a_deadlock"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide - Cause a deadlock

[← Minimize deadlocks](<09_Minimize_deadlocks.md>) · [Optimized locking and deadlocks →](<11_Optimized_locking_and_deadlocks.md>) · section 10/12 of [Deadlocks guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You might need to cause a deadlock for learning or demonstration purposes.

The following example works in the `AdventureWorksLT2019` sample database with the default schema and data when [READ_COMMITTED_SNAPSHOT has been enabled](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#read_committed_snapshot--on--off-). To download this sample, visit [AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure).

For an example that causes a deadlock when optimized locking is enabled, see [Optimized locking and deadlocks](#optimized-locking-and-deadlocks).

To cause a deadlock, you need to connect two sessions to the `AdventureWorksLT2019` database. We refer to these sessions as **Session A** and **Session B**. You can create these two sessions by creating two query windows in SQL Server Management Studio (SSMS).

In **Session A**, run the following batch. This code begins an [explicit transaction](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>) and executes a statement that updates the `SalesLT.Product` table. To do this, the transaction acquires an [update (U) lock](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>) on the qualifying rows in table `SalesLT.Product` which are then converted to exclusive (`X`) locks. We leave the transaction open.

```sql
BEGIN TRANSACTION;

UPDATE SalesLT.Product
    SET SellEndDate = SellEndDate + 1
WHERE Color = 'Red';
```

Now, in **Session B**, run the following batch. This code doesn't explicitly begin a transaction. Instead, it operates in [autocommit transaction mode](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>). This statement updates the `SalesLT.ProductDescription` table. The update takes an update (`U`) lock on the qualifying rows in the `SalesLT.ProductDescription` table. The query joins to other tables, including the `SalesLT.Product` table.

```sql
UPDATE SalesLT.ProductDescription
    SET Description = Description
FROM SalesLT.ProductDescription AS pd
     INNER JOIN SalesLT.ProductModelProductDescription AS pmpd
         ON pd.ProductDescriptionID = pmpd.ProductDescriptionID
     INNER JOIN SalesLT.ProductModel AS pm
         ON pmpd.ProductModelID = pm.ProductModelID
     INNER JOIN SalesLT.Product AS p
         ON pm.ProductModelID = p.ProductModelID
WHERE p.Color = 'Silver';
```

To complete this update, **Session B** needs shared (`S`) locks on rows in table `SalesLT.Product`, including the rows that are locked by **Session A**. **Session B** is blocked on `SalesLT.Product`.

Return to **Session A**. Run the following `UPDATE` statement. This statement executes as a part of the previously open transaction.

```sql
UPDATE SalesLT.ProductDescription
    SET Description = Description
FROM SalesLT.ProductDescription AS pd
     INNER JOIN SalesLT.ProductModelProductDescription AS pmpd
         ON pd.ProductDescriptionID = pmpd.ProductDescriptionID
     INNER JOIN SalesLT.ProductModel AS pm
         ON pmpd.ProductModelID = pm.ProductModelID
     INNER JOIN SalesLT.Product AS p
         ON pm.ProductModelID = p.ProductModelID
WHERE p.Color = 'Red';
```

The second update statement in **Session A** is blocked by **Session B** on the `SalesLT.ProductDescription`.

**Session A** and **Session B** are now mutually blocking one another. Neither transaction can proceed, as they each need a resource that is locked by the other.

After a few seconds, the deadlock monitor identifies that the transactions in **Session A** and **Session B** are mutually blocking one another, and that neither can make progress. You see a deadlock occur, with **Session A** chosen as the deadlock victim. **Session B** completes successfully. An error message appears in the query window of **Session A** with text similar to the following example:

```output
Msg 1205, Level 13, State 51, Line 7
Transaction (Process ID 51) was deadlocked on lock resources with another process and has been chosen as the deadlock victim. Rerun the transaction.
```

If a deadlock isn't raised, verify that `READ_COMMITTED_SNAPSHOT` is enabled in your sample database. Deadlocks can occur in any database configuration, but this example requires that `READ_COMMITTED_SNAPSHOT` is enabled.

You can view the details of the deadlock in the `ring_buffer` target of the `system_health` event session, which is enabled and active by default in SQL Server and Azure SQL Managed Instance. Consider the following query:

```sql
WITH cteDeadLocks ([Deadlock_XML])
AS (SELECT CAST (target_data AS XML) AS [Deadlock_XML]
    FROM sys.dm_xe_sessions AS xs
         INNER JOIN sys.dm_xe_session_targets AS xst
             ON xs.[address] = xst.event_session_address
    WHERE xs.[name] = 'system_health'
          AND xst.target_name = 'ring_buffer')
SELECT x.Graph.query('(event/data/value/deadlock)[1]') AS Deadlock_XML,
       x.Graph.value('(event/data/value/deadlock/process-list/process/@lastbatchstarted)[1]', 'datetime2(3)') AS when_occurred,
       DB_Name(x.Graph.value('(event/data/value/deadlock/process-list/process/@currentdb)[1]', 'int')) AS DB --Current database of the first listed process
FROM (SELECT Graph.query('.') AS Graph
      FROM cteDeadLocks AS c
      CROSS APPLY c.[Deadlock_XML].nodes('RingBufferTarget/event[@name="xml_deadlock_report"]') AS Deadlock_Report(Graph)) AS x
ORDER BY when_occurred DESC;
```

You can view the XML in the `Deadlock_XML` column inside SSMS, by selecting the cell that appears as a hyperlink. Save this output as a `.xdl` file, close, then reopen the `.xdl` file in SSMS for visual deadlock graph. The deadlock graph should look something like the following image.

![Screenshot of a visual deadlock graph in an .xdl file in SSMS.](<../../../_media/graphical_deadlock_xdl_14842a.png>)
