---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/07_Factors_affecting_latch_contention"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Factors affecting latch contention

[← Symptoms and causes of SQL Server latch contention](<06_Symptoms_and_causes_of_SQL_Server.md>) · [Diagnose SQL Server latch contention →](<08_Diagnose_SQL_Server_latch_contenti.md>) · section 7/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Latch contention that hinders performance in OLTP environments is typically caused by high concurrency related to one or more of the following factors:

| Factor | Details |
| --- | --- |
| **High number of logical CPUs used by SQL Server** | Latch contention can occur on any multi-core system. In SQLCAT experience excessive latch contention, which affects application performance beyond acceptable levels, has most commonly been observed on systems with 16+ CPU cores and might increase as more cores are made available. |
| **Schema design and access patterns** | Depth of B-tree, clustered and non-clustered index design, size and density of rows per page, and access patterns (read/write/delete activity) are factors that can contribute to excessive page latch contention. |
| **High degree of concurrency at the application level** | Excessive page latch contention typically occurs in conjunction with a high level of concurrent requests from the application tier. There are certain programming practices that can also introduce a high number of requests for a specific page. |
| **Layout of logical files used by SQL Server databases** | Logical file layout can affect the level of page latch contention caused by allocation structures such as Page Free Space (PFS), Global Allocation Map (GAM), Shared Global Allocation Map (SGAM), and Index Allocation Map (IAM) pages. For more information, see [TempDB Monitoring and Troubleshooting: Allocation Bottleneck](https://techcommunity.microsoft.com/blog/sqlserver/tempdb-monitoring-and-troubleshooting-allocation-bottleneck/383516). |
| **I/O subsystem performance** | Significant `PAGEIOLATCH` waits indicate SQL Server is waiting on the I/O subsystem. |

<a id="diagnosing-sql-server-latch-contention"></a>
