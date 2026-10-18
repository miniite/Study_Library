---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_guides"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-guides"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server internals and architecture guides

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-guides)

<!-- explainer:start -->
> **From Microsoft Learn** - SQL Server internals and architecture guides.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-guides](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-guides); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The following guides are available. They discuss general concepts and apply to all platforms that use the SQL Database Engine, unless stated otherwise in the respective guide.

- [Concurrency, locking, and contention](#concurrency-locking-and-contention)
- [Storage engine architecture and I/O](#storage-engine-architecture-and-io)
- [Query execution and optimization](#query-execution-and-optimization)
- [Memory, threads, and internal scheduling](#memory-threads-and-internal-scheduling)
- [High availability, migration, and validation](#high-availability-migration-and-validation)
- [Connectivity and authentication](#connectivity-and-authentication)

## Concurrency, locking, and contention

Use these guides to understand how SQL Server manages concurrent access to data and internal structures, and how to diagnose contention-related issues.

| Guide | Description |
| --- | --- |
| [Transaction locking and row versioning guide](<../../05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>) | Explains the locking and row versioning mechanisms that SQL Server uses to preserve transaction integrity. Describes how applications can efficiently control transactions. |
| [Deadlocks guide](<../../05_Concurrency/Deadlocks/sql_server_deadlocks_guide/_index.md>) | Deep dive on Database Engine deadlocks that competing locks cause. Explains how deadlocks form and how SQL Server detects and breaks them. |
| [Diagnose and resolve latch contention on SQL Server](<../../05_Concurrency/Latches/diagnose_resolve_latch_contention/_index.md>) | Focuses on identifying and resolving latch contention (notably page latch contention) in high-concurrency SQL Server workloads. |
| [Diagnose and resolve spinlock contention on SQL Server](<../../05_Concurrency/Latches/diagnose_resolve_spinlock_contention/_index.md>) | In-depth guide on identifying and resolving spinlock contention in high-concurrency SQL Server workloads. |

## Storage engine architecture and I/O

Use these guides to understand how SQL Server stores, accesses, and maintains data on disk.

| Guide | Description |
| --- | --- |
| [Page and extent architecture guide](<../Pages_and_Extents/pages_and_extents_architecture_guide/_index.md>) | Describes page and extent structures and how pages and extents are organized within data files. |
| [SQL Server I/O fundamentals](<sql_server_storage_guide/_index.md>) | Explains why I/O is core to the engine and discusses efficiency articles such as drive caching principles. It also discusses I/O reliability requirements. |
| [SQL Server transaction log architecture and management guide](<../Transaction_Log_and_Recovery/sql_server_transaction_log_architecture_and_m/_index.md>) | Explains the transaction log's role and provides details on the physical and logical architecture of the log. |
| [Ghost cleanup process guide](https://learn.microsoft.com/en-us/sql/relational-databases/ghost-record-cleanup-process-guide) | Describes ghost cleanup as a background process that physically removes rows previously marked for deletion. |

## Query execution and optimization

Use these guides to understand how SQL Server compiles, optimizes, and executes queries.

| Guide | Description |
| --- | --- |
| [Query processing architecture guide](<../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/_index.md>) | Describes how the Database Engine processes queries across storage architectures. It covers optimization and reuse through execution plan caching. |
| [Index architecture and design guide](<../../02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/_index.md>) | Covers index architecture and fundamentals. It provides best practices for designing effective indexes. |

## Memory, threads, and internal scheduling

Use these guides to understand how SQL Server manages memory and CPU resources internally.

| Guide | Description |
| --- | --- |
| [Memory management architecture guide](<memory_management_architecture_guide/_index.md>) | Describes SQL Server memory architecture and how SQL Server acquires and uses memory. It includes background on OS virtual memory. |
| [Thread and task architecture guide](<thread_and_task_architecture_guide/_index.md>) | Describes threading and task concepts in the context of OS scheduling. It explains how work is executed through threads and tasks. |
| [Security cache concepts](<security_cache/_index.md>) | Explains how SQL Server uses a security cache to validate permissions for principals accessing securables. |

## High availability, migration, and validation

Use these guides when deploying, migrating, or operating SQL Server in production environments.

| Guide | Description |
| --- | --- |
| [Always On availability groups troubleshooting and monitoring guide](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-guides/dn135328(v=sql.110)) | A troubleshooting and monitoring guide that also explicitly serves as a landing page pointing to other published resources for common AG scenarios and tools. |
| [Post-migration validation and optimization guide](<../../04_Query_Processing/Tuning_Methodology/post_migration_validation_and_optimization_gu/_index.md>) | Frames post-migration as reconciling data accuracy and completeness and uncovering performance issues, then enumerates common post-migration performance scenarios. |

## Connectivity and authentication

Use this guide to understand how clients authenticate and connect to SQL Server.

| Guide | Description |
| --- | --- |
| [Trace the network authentication process to the Database Engine](<database_engine_connection_open_network_trace.md>) | Walks through network traces that capture TCP connection establishment handshakes and authentication sequences between client and server. |
