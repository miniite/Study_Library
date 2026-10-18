---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/05_Latch_wait_types"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Latch wait types

[← SQL Server Superlatches and sublatches](<04_SQL_Server_Superlatches_and_sublat.md>) · [Symptoms and causes of SQL Server latch contention →](<06_Symptoms_and_causes_of_SQL_Server.md>) · section 5/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cumulative wait information is tracked by SQL Server and can be accessed using the Dynamic Management View (DMW) `sys.dm_os_wait_stats`. SQL Server employs three latch wait types as defined by the corresponding `wait_type` in the `sys.dm_os_wait_stats` DMV:

- **Buffer (BUF) latch:** used to guarantee consistency of index and data pages for user objects. They're also used to protect access to data pages that SQL Server uses for system objects. For example, pages that manage allocations are protected by buffer latches. These include the Page Free Space (PFS), Global Allocation Map (GAM), Shared Global Allocation Map (SGAM), and Index Allocation Map (IAM) pages. Buffer latches are reported in `sys.dm_os_wait_stats` with a `wait_type` of `PAGELATCH_*`.

- **Non-buffer (Non-BUF) latch:** used to guarantee consistency of any in-memory structures other than buffer pool pages. Any waits for non-buffer latches are reported as a `wait_type` of `LATCH_*`.

- **IO latch:** a subset of buffer latches that guarantee consistency of the same structures protected by buffer latches when these structures require loading into the buffer pool with an I/O operation. IO latches prevent another thread loading the same page into the buffer pool with an incompatible latch. Associated with a `wait_type` of `PAGEIOLATCH_*`.

  > **Note**
  > If you see significant `PAGEIOLATCH` waits, it means that SQL Server is waiting on the I/O subsystem. While a certain amount of `PAGEIOLATCH` waits is expected and normal behavior, if the average `PAGEIOLATCH` wait times are consistently above 10 milliseconds (ms) you should investigate why the I/O subsystem is under pressure.

If when examining the `sys.dm_os_wait_stats` DMV you encounter non-buffer latches, `sys.dm_os_latch_stats` must be examined to obtain a detailed breakdown of cumulative wait information for non-buffer latches. All buffer latch waits are classified under the `BUFFER` latch class, and the remaining are used to classify non-buffer latches.
