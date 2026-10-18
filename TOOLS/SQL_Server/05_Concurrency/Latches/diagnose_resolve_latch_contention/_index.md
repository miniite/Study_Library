---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server

**Learn page, split into 16 sections** · `troubleshooting` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention)

<!-- explainer:start -->
> **From Microsoft Learn** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This guide describes how to identify and resolve latch contention issues observed when running SQL Server applications on high concurrency systems with certain workloads.

As the number of CPU cores on servers continues to increase, the associated increase in concurrency can introduce contention points on data structures that must be accessed in a serial fashion within the database engine. This is especially true for high throughput/high concurrency transaction processing (OLTP) workloads. There are several tools, techniques, and ways to approach these challenges as well as practices that can be followed in designing applications that might help to avoid them altogether. This article discusses a particular type of contention on data structures that use spinlocks to serialize access to these data structures.

> **Note**
> This content was written by the Microsoft SQL Server Customer Advisory Team (SQLCAT) team based on their process for identifying and resolving issues related to page latch contention in SQL Server applications on high-concurrency systems. The recommendations and best practices documented here are based on real-world experience during the development and deployment of real-world OLTP systems.

## Sections (read in order)

1. [What is SQL Server latch contention?](<01_What_is_SQL_Server_latch_contentio.md>)
2. [How does SQL Server use latches?](<02_How_does_SQL_Server_use_latches.md>)
3. [SQL Server latch modes and compatibility](<03_SQL_Server_latch_modes_and_compati.md>)
4. [SQL Server Superlatches and sublatches](<04_SQL_Server_Superlatches_and_sublat.md>)
5. [Latch wait types](<05_Latch_wait_types.md>)
6. [Symptoms and causes of SQL Server latch contention](<06_Symptoms_and_causes_of_SQL_Server.md>)
7. [Factors affecting latch contention](<07_Factors_affecting_latch_contention.md>)
8. [Diagnose SQL Server latch contention](<08_Diagnose_SQL_Server_latch_contenti.md>)
9. [Analyze current wait buffer latches](<09_Analyze_current_wait_buffer_latche.md>)
10. [SQL Server latch contention scenarios](<10_SQL_Server_latch_contention_scenar.md>)
11. [Handle latch contention for different table patterns](<11_Handle_latch_contention_for_differ.md>)
12. [Summary of techniques used to address latch contention](<12_Summary_of_techniques_used_to_addr.md>)
13. [Walkthrough: Diagnose a latch contention](<13_Walkthrough_Diagnose_a_latch_conte.md>)
14. [Appendix: Alternate technique](<14_Appendix_Alternate_technique.md>)
15. [Appendix: SQL Server latch contention scripts](<15_Appendix_SQL_Server_latch_contenti.md>)
16. [Related content](<16_Related_content.md>)
