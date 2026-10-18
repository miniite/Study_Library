---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/save_showplan_xml_events_separately_sql_serve"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-showplan-xml-events-separately-sql-server-profiler"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Save Showplan XML events separately (SQL Server Profiler)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-showplan-xml-events-separately-sql-server-profiler)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to save Showplan XML events captured in traces to separate files by using SQL Server Profiler. Open the files in SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-showplan-xml-events-separately-sql-server-profiler](https://learn.microsoft.com/en-us/sql/relational-databases/performance/save-showplan-xml-events-separately-sql-server-profiler); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This topic describes how to save **Showplan XML** events that are captured in traces into separate .SQLPlan files by using SQL Server Profiler. You can open the **Showplan XML** event files in SQL Server Management Studio so that you can view the graphical execution plan for each event.  
  
## Save Showplan XML events separately  
  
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
  
7. In the **Events** data column, expand the **Performance** event category, and then select the **Showplan XML** check box. If the **Performance** event category is not available, select **Show all events** to display it.  
  
     The **Events Extraction Settings** tab is added to the **Trace Properties** dialog box.  
  
8. On the **Events Extraction Settings** tab, select **Save XML Showplan events separately**.  
  
9. In the **Save As** dialog box, enter the name of the file in which to store the **Showplan XML** events.  
  
10. Select **All XML Showplan batches in a single file** to save all **Showplan XML** events in a single XML file. Or select **Each XML Showplan batch in a distinct file** to create a new XML file for each **Showplan XML** event.  
  
11. To view the **Showplan XML** event file in SQL Server Management Studio, on the **File** menu, point to **Open**, and select **File**. Browse to the directory where you saved the **Showplan XML** event file or files to select one and open it. **Showplan XML** event files have a .SQLPlan file extension.  

## Related content

- [Analyze queries with SHOWPLAN results in SQL Server Profiler](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/analyze-queries-with-showplan-results-in-sql-server-profiler)
