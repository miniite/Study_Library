---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/guidelines_for_online_index_operations/02_Performance_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guidelines for online index operations - Performance considerations

[← Disk space considerations](<01_Disk_space_considerations.md>) · [Transaction log considerations →](<03_Transaction_log_considerations.md>) · section 2/5 of [Guidelines for online index operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Guidelines for online index operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Although online index operations permit concurrent user update activity, the index operations can take longer if the update activity is heavy. Typically, online index operations are slower than equivalent offline index operations, regardless of the concurrent update activity level.

Because both the source and target structures are maintained during the online index operation, the resource usage for insert, update, and delete transactions is increased, potentially doubled. This could cause a decrease in performance and greater resource usage, especially CPU time, during the index operation. Online index operations are fully logged.

Although we recommend online operations, you should evaluate your environment and specific requirements. It might be optimal to run index operations offline. In doing so, user access to the data is restricted during the operation, but the operation finishes faster and uses fewer resources.

On multiprocessor computers that are running SQL Server 2016 (13.x) and later versions, index operations can use parallelism to perform the scan and sort operations associated with the index statement. You can use the `MAXDOP` index option to control the degree of parallelism of the online index operation. In this way, you can balance the resources that are used by index operation with resources of the concurrent users. For more information, see [Configure parallel index operations](<../configure_parallel_index_operations.md>). For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

Because a shared (`S`) lock or a schema modification (`Sch-M`) lock is held in the final phase of the index operation, be careful when you run an online index operation inside an explicit user transaction, such as `BEGIN TRANSACTION ... COMMIT` block. Doing this causes the locks to be held until the end of the transaction, potentially blocking other workloads.

If index page locks are disabled using `ALLOW_PAGE_LOCKS = OFF`, online index rebuild can increase index fragmentation when it runs with `MAXDOP` greater than 1. For more information, see [How It Works: Online Index Rebuild - Can Cause Increased Fragmentation](https://techcommunity.microsoft.com/blog/sqlserversupport/how-it-works-online-index-rebuild---can-cause-increased-fragmentation/317246).
