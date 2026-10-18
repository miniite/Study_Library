---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/10_SQL_Server_latch_contention_scenar"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - SQL Server latch contention scenarios

[← Analyze current wait buffer latches](<09_Analyze_current_wait_buffer_latche.md>) · [Handle latch contention for different table patterns →](<11_Handle_latch_contention_for_differ.md>) · section 10/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following scenarios have been observed to cause excessive latch contention.

### Last page/trailing page insert contention

A common OLTP practice is to create a clustered index on an identity or date column. This helps maintain good physical organization of the index, which can greatly benefit performance of both reads and writes to the index. This schema design can inadvertently lead to latch contention however. This issue is most commonly seen with a large table, with small rows; and inserts into an index containing a sequentially increasing leading key column such as ascending integer or datetime key. In this scenario, the application rarely if ever performs updates or deletes, the exception being for archiving operations.

In the following example, thread one and thread two both want to perform an insert of a record that will be stored on page 299. From a logical locking perspective, there's no problem, as row level locks are used, and exclusive locks on both records on the same page can be held at the same time. However to ensure integrity of physical memory only one thread at a time can acquire an exclusive latch so access to the page is serialized to prevent lost updates in memory. In this case, thread 1 acquires the exclusive latch; and thread 2 waits, which registers a `PAGELATCH_EX` wait for this resource in the wait statistics. This is displayed through the `wait_type` value in the `sys.dm_os_waiting_tasks` DMV.

![Diagram of exclusive page latch on last row.](<../../../_media/image10_b3fb51.png>)

This contention is commonly referred to as "Last Page Insert" contention because it occurs on the right-most edge of the B-tree as displayed in the following diagram:

![Diagram of last page insert contention.](<../../../_media/image11_aa8146.png>)

This type of latch contention can be explained as follows. When a new row is inserted into an index, SQL Server uses the following algorithm to execute the modification:

1. Traverse the B-tree to locate the correct page to hold the new record.

1. Latch the page with `PAGELATCH_EX`, preventing others from modifying it, and acquire shared latches (`PAGELATCH_SH`) on all the non-leaf pages.

   > **Note**
   > In some cases, the SQL Engine requires `EX` latches to be acquired on non-leaf B-tree pages as well. For example, when a page-split occurs, any pages that are directly affected need to be exclusively latched (`PAGELATCH_EX`).

1. Record a log entry that the row has been modified.

1. Add the row to the page and mark the page as dirty.

1. Unlatch all pages.

If the table index is based upon a sequentially increasing key, each new insert goes to the same page at the end of the B-tree, until that page is full. Under high-concurrency scenarios, this might cause contention on the rightmost edge of the B-tree and can occur on clustered and non-clustered indexes. Tables that are affected by this type of contention primarily accept `INSERT` queries, and pages for the problematic indexes are normally relatively dense (for example, a row size \~165 bytes (including row overhead) equals ~49 rows per page). In this insert-heavy example, we expect `PAGELATCH_EX`/`PAGELATCH_SH` waits to occur, and this is the typical observation. To examine Page Latch waits vs. Tree Page Latch waits, use the `sys.dm_db_index_operational_stats` DMV.

The following table summarizes the major factors observed with this type of latch contention:

| Factor | Typical observations |
| --- | --- |
| **Logical CPUs in use by SQL Server** | This type of latch contention occurs mainly on 16+ CPU core systems and most commonly on 32+ CPU core systems. |
| **Schema design and access patterns** | Uses a sequentially increasing identity value as a leading column in an index on a table for transactional data.<br /><br />The index has an increasing primary key with a high rate of inserts.<br /><br />The index has at least one sequentially increasing column value.<br /><br />Typically small row size with many rows per page. |
| **Wait type observed** | Many threads contending for same resource with exclusive (`EX`) or shared (`SH`) latch waits associated with the same resource_description in the `sys.dm_os_waiting_tasks` DMV as returned by the [Query sys.dm_os_waiting_tasks Ordered by Wait Duration](#waiting-tasks-script2). |
| **Design factors to consider** | Consider changing the order of the index columns as described in the Non-sequential index mitigation strategy if you can guarantee that inserts are distributed across the B-tree uniformly all of the time.<br /><br />If the Hash partition mitigation strategy is used, it removes the ability to use partitioning for any other purposes such as sliding window archiving.<br /><br />Use of the Hash partition mitigation strategy can lead to partition elimination problems for `SELECT` queries used by the application. |

### Latch contention on small tables with a non-clustered index and random inserts (queue table)

This scenario is typically seen when a SQL table is used as a temporary queue (for example, in an asynchronous messaging system).

In this scenario exclusive (`EX`) and shared (`SH`) latch contention can occur under the following conditions:

- Insert, select, update, or delete operations occur under high concurrency.
- Row size is relatively small (leading to dense pages).
- The number of rows in the table is relatively small; leading to a shallow B-tree, defined by having an index depth of two or three.

> **Note**
> Even B-trees with a greater depth than this can experience contention with this type of access pattern, if the frequency of data manipulation language (DML) and concurrency of the system is high enough. The level of latch contention might become pronounced as concurrency increases when 16 or more CPU cores are available to the system.

Latch contention can occur even if access is random across the B-tree such as when a non-sequential column is the leading key in a clustered index. The following screenshot is from a system experiencing this type of latch contention. In this example, contention is due to the density of the pages caused by small row size and a relatively shallow B-tree. As concurrency increases, latch contention on pages occurs even though inserts are random across the B-tree since a GUID was the leading column in the index.

In the following screenshot, the waits occur on both buffer data pages and pages free space (PFS) pages. Even when the number of data files was increased, latch contention was prevalent on buffer data pages.

![Screenshot of wait types.](<../../../_media/image12_1a6046.png>)

The following table summarizes the major factors observed with this type of latch contention:

| Factor | Typical observations |
| --- | --- |
| **Logical CPUs in use by SQL Server** | Latch contention occurs mainly on computers with 16+ CPU cores. |
| **Schema Design and Access Patterns** | High rate of insert/select/update/delete access patterns against small tables.<br /><br />Shallow B-tree (index depth of two or three).<br /><br />Small row size (many records per page). |
| **Level of concurrency** | Latch contention occurs only under high levels of concurrent requests from the application tier. |
| **Wait type observed** | Observe waits on buffer (`PAGELATCH_EX` and `PAGELATCH_SH`) and non-buffer latch `ACCESS_METHODS_HOBT_VIRTUAL_ROOT` due to root splits. Also `PAGELATCH_UP` waits on PFS pages. For more information about non-buffer latch waits, see [sys.dm_os_latch_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-latch-stats-transact-sql) in SQL Server help. |

The combination of a shallow B-Tree and random inserts across the index is prone to causing page splits in the B-tree. In order to perform a page split, SQL Server must acquire shared (`SH`) latches at all levels, and then acquire exclusive (`EX`) latches on pages in the B-tree that are involved in the page splits. Also when concurrency is high and data is continually inserted and deleted, B-tree root splits might occur. In this case, other inserts might have to wait for any non-buffer latches acquired on the B-tree. This is manifested as a large number of waits on the `ACCESS_METHODS_HOBT_VIRTUAL_ROOT` latch type observed in the `sys.dm_os_latch_stats` DMV.

The following script can be modified to determine the depth of the B-tree for the indexes on the affected table.

```sql
SELECT
    o.name AS [table],
    i.name AS [index],
    indexProperty(object_id(o.name), i.name, 'indexDepth') + indexProperty(object_id(o.name), i.name, 'isClustered') AS depth, --clustered index depth reported doesn't count leaf level
    i.[rows] AS [rows],
    i.origFillFactor AS [fillFactor],
    CASE (indexProperty(object_id(o.name), i.name, 'isClustered'))
        WHEN 1 THEN 'clustered'
        WHEN 0 THEN 'nonclustered'
        ELSE 'statistic'
    END AS type
FROM sysIndexes AS i
     INNER JOIN sysObjects AS o
         ON o.id = i.id
WHERE o.type = 'u'
      AND indexProperty(object_id(o.name), i.name, 'isHypothetical') = 0 --filter out hypothetical indexes
      AND indexProperty(object_id(o.name), i.name, 'isStatistics') = 0 --filter out statistics
ORDER BY o.name;
```

### Latch contention on page free space (PFS) pages

PFS stands for Page Free Space, SQL Server allocates one PFS page for every 8088 pages (starting with `PageID` = `1`) in each database file. Each byte in the PFS page records information including how much free space is on the page, if it's allocated or not and whether the page stores ghost records. The PFS page contains information about the pages available for allocation when a new page is required by an insert or update operation. The PFS page must be updated in several scenarios, including when any allocations or deallocations occur. Since the use of an update (UP) latch is required to protect the PFS page, latch contention on PFS pages can occur if you have relatively few data files in a filegroup and a large number of CPU cores. A simple way to resolve this is to increase the number of files per filegroup.

> **Warning**
> Increasing the number of files per filegroup might adversely affect performance of certain loads, such as loads with many large sort operations that spill memory to disk.

If many `PAGELATCH_UP` waits are observed for PFS or SGAM pages in `tempdb`, complete these steps to eliminate this bottleneck:

1. Add data files to `tempdb` so that the number of tempdb data files is equal to the number of processor cores in your server.

1. Enable SQL Server trace flag 1118.

For more information about allocation bottlenecks caused by contention on system pages, see the blog post [What is allocation bottleneck?](https://techcommunity.microsoft.com/blog/sqlserver/what-is-allocation-bottleneck/383513)

### Table-valued functions and latch contention on tempdb

There are other factors beyond allocation contention that can cause latch contention on `tempdb`, such as heavy TVF use within queries.

<a id="handling-latch-contention-for-different-table-patterns"></a>
