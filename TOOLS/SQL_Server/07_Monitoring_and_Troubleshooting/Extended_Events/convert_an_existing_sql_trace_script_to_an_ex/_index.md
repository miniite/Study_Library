---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/convert_an_existing_sql_trace_script_to_an_ex"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/convert-an-existing-sql-trace-script-to-an-extended-events-session"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert an Existing SQL Trace Script to an Extended Events Session

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/convert-an-existing-sql-trace-script-to-an-extended-events-session)

<!-- explainer:start -->
> **From Microsoft Learn** - Use these procedures to create an Extended Events session equivalent to an existing SQL Trace script that you want to convert.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/convert-an-existing-sql-trace-script-to-an-extended-events-session](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/convert-an-existing-sql-trace-script-to-an-extended-events-session); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  If you have an existing SQL Trace script that you want to convert to an Extended Events session, you can use the procedures in this topic to create an equivalent Extended Events session. By using the information in the trace_xe_action_map and trace_xe_event_map system tables, you can collect the information that you must have to do the conversion.  
  
 The steps include the following:  
  
1.  Execute the existing script to create a SQL Trace session, and then obtain the ID of the trace.  
  
2.  Run a query that uses the fn_trace_geteventinfo function to find the equivalent Extended Events events and actions for each SQL Trace event class and its associated columns.  
  
3.  Use the fn_trace_getfilterinfo function to list the filters and the equivalent Extended Events actions to use.  
  
4.  Manually create an Extended Events session, using the equivalent Extended Events events, actions, and predicates (filters).

## Sections (read in order)

1. [To obtain the trace ID + To determine the Extended Events equivalents](<01_To_obtain_the_trace_ID_To_determin.md>)
2. [To create the Extended Events session](<02_To_create_the_Extended_Events_sess.md>)
3. [To view the results](<03_To_view_the_results.md>)
4. [Example](<04_Example.md>)
