---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/04_SQL_Server_Superlatches_and_sublat"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - SQL Server Superlatches and sublatches

[← SQL Server latch modes and compatibility](<03_SQL_Server_latch_modes_and_compati.md>) · [Latch wait types →](<05_Latch_wait_types.md>) · section 4/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With the increasing presence of NUMA based multiple socket / multi-core systems, SQL Server 2005 introduced Superlatches, also known as sublatches, which are effective only on systems with 32 or more logical processors. Superlatches improve efficiency of the SQL engine for certain usage patterns in highly concurrent OLTP workloads; for example, when certain pages have a pattern of heavy read-only shared (`SH`) access, but are written to rarely. An example of a page with such an access pattern is a B-tree (that is, index) root page; the SQL engine requires that a shared latch is held on the root page when a page-split occurs at any level in the B-tree. In an insert-heavy and high-concurrency OLTP workload, the number of page splits increase broadly in line with throughput, which can degrade performance. Superlatches can enable increased performance for accessing shared pages where multiple concurrently running worker threads require `SH` latches. To accomplish this, the SQL Server Engine dynamically promotes a latch on such a page to a Superlatch. A Superlatch partitions a single latch into an array of sublatch structures, one sublatch per partition per CPU core, whereby the main latch becomes a proxy redirector and global state synchronization isn't required for read-only latches. In doing so, the worker, which is always assigned to a specific CPU, only needs to acquire the shared (`SH`) sublatch assigned to the local scheduler.

> **Note**
> Documentation uses the term B-tree generally in reference to indexes. In rowstore indexes, the Database Engine implements a B+ tree. This does not apply to columnstore indexes or indexes on memory-optimized tables. For more information, see the [SQL Server and Azure SQL index architecture and design guide](<../../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>).

Acquisition of compatible latches, such as a shared Superlatch uses fewer resources and scales access to hot pages better than a non-partitioned shared latch because removing the global state synchronization requirement significantly improves performance by only accessing local NUMA memory. Conversely, acquiring an exclusive (`EX`) Superlatch is more expensive than acquiring an `EX` regular latch as SQL must signal across all sublatches. When a Superlatch is observed to use a pattern of heavy `EX` access, the SQL Engine can demote it after the page is discarded from the buffer pool. The following diagram depicts a normal latch and a partitioned Superlatch:

![Diagram of SQL Server Superlatch.](<../../../_media/image4_3aefdf.png>)

Use the **SQL Server:Latches** object and associated counters in Performance Monitor to gather information about Superlatches, including the number of Superlatches, Superlatch promotions per second, and Superlatch demotions per second. For more information about the **SQL Server:Latches** object and associated counters, see [SQL Server, Latches object](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/sql-server-latches-object).
