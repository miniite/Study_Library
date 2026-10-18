---
id: "TOOLS/SQL_Server/04_Query_Processing/Automatic_Tuning/automatic_tuning/01_Why_automatic_tuning"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Automatic_Tuning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/automatic-tuning/automatic-tuning"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic tuning - Why automatic tuning?

[← overview](<_index.md>) · [Automatic plan correction →](<02_Automatic_plan_correction.md>) · section 1/4 of [Automatic tuning](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about automatic tuning in SQL Server and Azure SQL Database
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/automatic-tuning/automatic-tuning](https://learn.microsoft.com/en-us/sql/relational-databases/automatic-tuning/automatic-tuning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Three of the main tasks in classic database administration are monitoring the workload, identifying critical Transact-SQL queries, and identifying indexes that should be added to improve performance, or indexes that are rarely used and could be removed to improve performance. The SQL Server Database Engine provides detailed insight into the queries and indexes that you need to monitor. However, constantly monitoring a database is a hard and tedious task, especially when dealing with many databases. Managing a huge number of databases might be impossible to do efficiently. Instead of monitoring and tuning your database manually, you might consider delegating some of the monitoring and tuning actions to the Database Engine using automatic tuning feature.

### How does automatic tuning work?

Automatic tuning is a continuous monitoring and analysis process that constantly learns about the characteristics of your workload and identifies potential issues and improvements.

![Automatic tuning process.](<../../../_media/tuning_process_00e02a.png>)

This process enables the database to dynamically adapt to your workload by finding what indexes and plans might improve the performance of your workloads and what indexes affect your workloads. Based on these findings, automatic tuning applies tuning actions that improve the performance of your workload. In addition, automatic tuning continuously monitors the performance of the database after implementing any changes to ensure that it improves performance of your workload. Any action that didn't improve performance is automatically reverted. This verification process is a key feature that ensures any change made by automatic tuning does not decrease the overall performance of your workload.
