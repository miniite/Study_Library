---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/save_deadlock_graphs_sql_server_profiler"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-deadlock-graphs-sql-server-profiler"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Save deadlock graphs (SQL Server Profiler)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-deadlock-graphs-sql-server-profiler)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to save a deadlock graph by using SQL Server Profiler. Deadlock graphs are saved as XML files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-deadlock-graphs-sql-server-profiler](https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-deadlock-graphs-sql-server-profiler); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This topic describes how to save a deadlock graph by using SQL Server Profiler. Deadlock graphs are saved as XML files.  
  
## Save deadlock graph events separately  
  
1. On the **File** menu, select **New Trace**, and then connect to an instance of SQL Server.  
  
     The **Trace Properties** dialog box appears.  
  
    > **Note**
    >  If you select **Start tracing immediately after making connection**, the **Trace Properties** dialog box fails to appear, and the trace begins instead. To turn off this setting, on the **Tools** menu, select **Options**, and clear the **Start tracing immediately after making connection** check box.  
  
2. In the **Trace Properties** dialog box, type a name for the trace in the **Trace name** box.  
  
3. In the **Use the template** list, select a trace template on which to base the trace. If you don't want to use a template, select **Blank**.  
  
4. Do one of the following:  
  
    -   To capture the trace to a file, select the **Save to file** check box. Specify a value for **Set maximum file size**.  
  
         Optionally, select the **Enable file rollover** and **Server processes trace data** check boxes. 
  
    -   To capture the trace to a database table, select the **Save to table** check box.  
  
         Optionally, select **Set maximum rows**, and specify a value.  
  
5. Optionally, select the **Enable trace stop time** check box, and specify a stop date and time. 
  
6. Select the **Events Selection** tab.  
  
7. In the **Events** data column, expand the **Locks** event category, and then select the **Deadlock graph** check box. If the **Locks** event category isn't available, select the **Show all events** check box to display it.  
  
     The **Events Extraction Settings** tab is added to the **Trace Properties** dialog box.  
  
8. On the **Events Extraction Settings** tab, select **Save Deadlock XML Events Separately**.  
  
9. In the **Save As** dialog box, enter the name of the file where you want to store the deadlock graph events.  
  
10. Select **All Deadlock XML batches in a single file** to save all deadlock graph events in a single XML file. Or select **Each Deadlock XML batch in a distinct file** to create a new XML file for each deadlock graph.  
  
 After you save the deadlock file, you can open the file in SQL Server Management Studio. For more information, see [Open, view, and print a deadlock file &#40;SQL Server Management Studio&#41;](<open_view_and_print_a_deadlock_file_sql_serve.md>).  
  
## Related content

- [Analyze deadlocks with SQL Server Profiler](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/analyze-deadlocks-with-sql-server-profiler)
