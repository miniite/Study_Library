---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide/04_Deadlock_information_tools"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide - Deadlock information tools

[← Deadlock detection](<03_Deadlock_detection.md>) · [Deadlock information tools - Deadlock extended event →](<05_Deadlock_information_tools_Deadloc.md>) · section 4/12 of [Deadlocks guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view deadlock information, the Database Engine provides monitoring tools in the form of the `xml_deadlock_report` extended event, two trace flags, and the deadlock graph event in SQL Profiler.

The `xml_deadlock_report` extended event is the recommended method for capturing deadlock information.

<a id="deadlock_xevent"></a>
