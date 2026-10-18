---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/07_Diagnostic_additions_for_optimized"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Diagnostic additions for optimized locking

[← Lock after qualification (LAQ)](<06_Lock_after_qualification_LAQ.md>) · [Best practices with optimized locking →](<08_Best_practices_with_optimized_lock.md>) · section 7/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following improvements help you monitor and troubleshoot blocking and deadlocks when optimized locking is enabled:

- Wait types for optimized locking
  - `XACT` wait types for the `S` lock on the TID, and resource descriptions in [sys.dm_os_wait_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-wait-stats-transact-sql#lck_m_s_xact):
    - `LCK_M_S_XACT_READ` - Occurs when a task is waiting for a shared lock on an `XACT` `wait_resource` type, with an intent to read.
    - `LCK_M_S_XACT_MODIFY` - Occurs when a task is waiting for a shared lock on an `XACT` `wait_resource` type, with an intent to modify.
    - `LCK_M_S_XACT` - Occurs when a task is waiting for a shared lock on an `XACT` `wait_resource` type, where the intent can't be inferred. This scenario isn't common.
- Locking resources visibility
  - `XACT` locking resources. For more information, see `resource_description` in [sys.dm_tran_locks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-locks-transact-sql).
- Wait resource visibility
  - `XACT` wait resources. For more information, see `wait_resource` in [sys.dm_exec_requests](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-requests-transact-sql).
- Deadlock graph
  - Under each resource in the deadlock report `<resource-list>`, each `<xactlock>` element reports the underlying resources and specific information for locks of each member of a deadlock. For more information and an example, see [Optimized locking and deadlocks](<../../Deadlocks/sql_server_deadlocks_guide/11_Optimized_locking_and_deadlocks.md#optimized-locking-and-deadlocks>).
- Extended events
  - The `lock_after_qual_stmt_abort` event fires when a statement is internally reprocessed because of a conflict with another transaction. For more information, see [Lock after qualification (LAQ)](#lock-after-qualification-laq).
  - The `locking_stats` event fires for every database every several minutes and provides aggregate locking statistics for the time interval, such as the number of lock escalations, whether TID locking and LAQ components of optimized locking are enabled, and the number of queries where LAQ wasn't used for various reasons. This event fires even if optimized locking is disabled.
  - In SQL Server and Azure SQL Managed Instance, the `locking_stats2` event fires for every database every several minutes and provides the [skip index locks](#skip-index-locks-sil) and [LAQ heuristics](#laq-heuristics) statistics for the time interval.
