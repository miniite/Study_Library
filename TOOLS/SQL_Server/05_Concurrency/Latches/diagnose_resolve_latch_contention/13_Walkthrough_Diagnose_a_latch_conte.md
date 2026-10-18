---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/13_Walkthrough_Diagnose_a_latch_conte"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Walkthrough: Diagnose a latch contention

[← Summary of techniques used to address latch contention](<12_Summary_of_techniques_used_to_addr.md>) · [Appendix: Alternate technique →](<14_Appendix_Alternate_technique.md>) · section 13/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following walkthrough demonstrates the tools and techniques described in [Diagnosing SQL Server Latch Contention](#diagnosing-sql-server-latch-contention) and [Handling Latch Contention for Different Table Patterns](#handling-latch-contention-for-different-table-patterns) to resolve a problem in a real world scenario. This scenario describes a customer engagement to perform load testing of a point of sales system, which simulated approximately 8,000 stores performing transactions against a SQL Server application running on an 8 socket, 32 physical core system with 256 GB of memory.

The following diagram details the hardware used to test the point of sales system:

![Diagram of point of sales system test environment.](<../../../_media/image19_0fb560.png>)

### Symptom: Hot latches

In this case, we observed high waits for `PAGELATCH_EX` where we typically define high as an average of more than 1 ms. In this case, we consistently observed waits exceeding 20 ms.

![Screenshot of hot latches.](<../../../_media/image20_a414da.png>)

Once we determined that latch contention was problematic, we then set out to determine what was causing the latch contention.

<a id="isolating-the-object-causing-latch-contention"></a>

### Isolate the object causing latch contention

The following script uses the resource_description column to isolate which index was causing the `PAGELATCH_EX` contention:

> **Note**
> The resource_description column returned by this script provides the resource description in the format `<DatabaseID,FileID,PageID>`, where the name of the database associated with `DatabaseID` can be determined by passing the value of `DatabaseID` to the `DB_NAME()` function.

```sql
SELECT wt.session_id,
       wt.wait_type,
       wt.wait_duration_ms,
       s.name AS schema_name,
       o.name AS object_name,
       i.name AS index_name
FROM sys.dm_os_buffer_descriptors AS bd
     INNER JOIN (SELECT *,
             --resource_description
             CHARINDEX(':', resource_description) AS file_index,
             CHARINDEX(':', resource_description, CHARINDEX(':', resource_description) + 1) AS page_index,
             resource_description AS rd
      FROM sys.dm_os_waiting_tasks AS wt
      WHERE wait_type LIKE 'PAGELATCH%') AS wt
     ON bd.database_id = SUBSTRING(wt.rd, 0, wt.file_index)
        AND bd.file_id = SUBSTRING(wt.rd, wt.file_index + 1, 1) --wt.page_index)
        AND bd.page_id = SUBSTRING(wt.rd, wt.page_index + 1, LEN(wt.rd))
     INNER JOIN sys.allocation_units AS au
         ON bd.allocation_unit_id = au.allocation_unit_id
     INNER JOIN sys.partitions AS p
         ON au.container_id = p.partition_id
     INNER JOIN sys.indexes AS i
         ON p.index_id = i.index_id
        AND p.object_id = i.object_id
     INNER JOIN sys.objects AS o
         ON i.object_id = o.object_id
     INNER JOIN sys.schemas AS s
         ON o.schema_id = s.schema_id
ORDER BY wt.wait_duration_ms DESC;
```

As shown here, the contention is on the table `LATCHTEST` and index name `CIX_LATCHTEST`. Note names have been changed to anonymize the workload.

![Screenshot of LATCHTEST contention.](<../../../_media/image21_8bf5ff.png>)

For a more advanced script that polls repeatedly and uses a temporary table to determine the total waiting time over a configurable period see [Query Buffer Descriptors to Determine Objects Causing Latch Contention](#query-buffer-descriptors) in the Appendix.

### Alternative technique to isolate the object causing latch contention

Sometimes it can be impractical to query `sys.dm_os_buffer_descriptors`. As the memory in the system, and available to the buffer pool increases so does the time required to run this DMV. On a 256-GB system, it might take up to 10 minutes or more for this DMV to run. An alternative technique is available and is broadly outlined as follows and is illustrated with a different workload, which we ran in the lab:

1. Query current waiting tasks, using the Appendix script [Query sys.dm_os_waiting_tasks Ordered by Wait Duration](#waiting-tasks-script2).

1. Identify the key page where a convoy is observed, which happens when multiple threads are contending on the same page. In this example, the threads performing the insert are contending on the trailing page in the B-tree and wait until they can acquire an `EX` latch. This is indicated by the resource_description in the first query, in our case `8:1:111305`.

1. Enable trace flag 3604, which exposes further information about the page via `DBCC PAGE` with the following syntax, substitute the value you obtained via the resource_description for the value in parentheses:

   Enable trace flag 3604 to enable console output:

   ```sql
   DBCC TRACEON (3604);
   ```

   Examine the details of the page:

   ```sql
   DBCC PAGE (8, 1, 111305, -1);
   ```

1. Examine the DBCC output. There should be an associated Metadata ObjectID, in our case `78623323`.

   ![Screenshot of Metadata ObjectID.](<../../../_media/image22_38d46f.png>)

1. We can now run the following command to determine the name of the object causing the contention, which as expected is `LATCHTEST`.

   > **Note**
   > Ensure you're in the correct database context, otherwise the query returns `NULL`.

   ```sql
   --get object name
   SELECT OBJECT_NAME(78623323);
   ```

   ![Screenshot of object name.](<../../../_media/image23_b6b9d8.png>)

### Summary and results

Using the technique above we were able to confirm that the contention was occurring on a clustered index with a sequentially increasing key value on the table which by far received the highest number of inserts. This type of contention isn't uncommon for indexes with a sequentially increasing key value such as datetime, identity or an application-generated `TransactionID`.

To resolve this issue, we used [hash partitioning with a computed column](#use-hash-partitioning-with-a-computed-column) and observed a 690% performance improvement. The following table summarizes the performance of the application before and after implementing hash partitioning with a computed column. The CPU utilization increases broadly in line with throughput as expected after the latch contention bottleneck was removed:

| Measurement | Before hash partitioning | After hash partitioning |
| --- | --- | --- |
| Business Transactions/Sec | 36 | 249 |
| Average Page Latch Wait Time | 36 milliseconds | 0.6 milliseconds |
| Latch Waits/Sec | 9,562 | 2,873 |
| SQL Processor Time | 24% | 78% |
| SQL Batch Requests/sec | 12,368 | 47,045 |

As can be seen from the previous table, correctly identifying and resolving performance issues caused by excessive page latch contention can have a positive effect on overall application performance.
