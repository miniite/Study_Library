---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/performance_monitoring_and_tuning_tools/01_Choose_a_monitoring_tool"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-monitoring-and-tuning-tools"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance monitoring and tuning tools - Choose a monitoring tool

[← overview](<_index.md>) · [Windows monitoring tools →](<02_Windows_monitoring_tools.md>) · section 1/2 of [Performance monitoring and tuning tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about SQL Server monitoring and tuning tools and how to choose the right one depending on the type of monitoring and the events to monitor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-monitoring-and-tuning-tools](https://learn.microsoft.com/en-us/sql/relational-databases/performance/performance-monitoring-and-tuning-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The choice of a monitoring tool depends on the event or activity to be monitored.

| Event or activity | Extended Events | SQL Server Profiler | Distributed Replay | System Monitor | Activity Monitor | Transact-SQL | Error logs | Performance Dashboard |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Trend analysis | Yes | Yes | | Yes | | | | |
| Replaying captured events | | Yes (From a single computer) | Yes (From multiple computers) | | | | | |
| Ad hoc monitoring | Yes <sup>1</sup> | Yes | | | Yes | Yes | Yes | Yes |
| Generating alerts | | | | Yes | | | | |
| Graphical interface | Yes | Yes | | Yes | Yes | | Yes | Yes |
| Using within custom application | Yes | Yes <sup>2</sup> | | | | Yes | | |

<sup>1</sup> Using [Use the SSMS XEvent Profiler](<../../Extended_Events/use_the_ssms_xe_profiler.md>)
<sup>2</sup> Using SQL Server Profiler system stored procedures.
