---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sql_server_in_memory_oltp_internals_download"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-in-memory-oltp-internals-download"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server In-Memory OLTP internals

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-in-memory-oltp-internals-download)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the implementation of SQL Server In-memory OLTP technology, which declares tables as memory optimized to enable In-Memory OLTP capabilities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-in-memory-oltp-internals-download](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-in-memory-oltp-internals-download); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

## In-Memory OLTP

In-Memory OLTP helps you take advantage of large amounts of memory and many dozens of cores to increase performance for OLTP operations by up to 30 to 40 times. This article describes the implementation of SQL Server 2016's In-memory OLTP technology as of SQL Server 2016 RTM.

Use In-Memory OLTP to declare memory optimized tables, which are fully transactional and accessible by using Transact-SQL. Compile Transact-SQL stored procedures, triggers, and scalar UDFs to machine code for further performance improvements on memory-optimized tables. The engine is designed for high concurrency with no blocking.

## Download whitepaper

**Writer**: Kalen Delaney

**Technical Reviewers**: Sunil Agarwal and Jos de Bruijn

**Published**: June 2016

**Download**: [SQL Server In-Memory OLTP Internals for SQL Server 2016](https://download.microsoft.com/download/8/3/6/8360731A-A27C-4684-BC88-FC7B5849A133/SQL_Server_2016_In_Memory_OLTP_White_Paper.pdf).

## Related content

- [In-Memory OLTP overview and usage scenarios](<overview_and_usage_scenarios/_index.md>)
- [Introduction to Memory-Optimized Tables](<introduction_to_memory_optimized_tables/_index.md>)
- [Requirements for using memory-optimized tables](<requirements_for_using_memory_optimized_table.md>)
