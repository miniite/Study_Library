---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/start_and_use_the_database_engine_tuning_advi/03_Create_a_workload"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and use the Database Engine Tuning Advisor - Create a workload

[← Start the Database Engine Tuning Advisor](<02_Start_the_Database_Engine_Tuning_A.md>) · [Tune a database →](<04_Tune_a_database.md>) · section 3/7 of [Start and use the Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to start and use Database Engine Tuning Advisor in SQL Server to create workloads, tune databases, and create XML input files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A workload is a set of Transact-SQL statements that execute against a database or databases that you want to tune. Database Engine Tuning Advisor analyzes these workloads to recommend indexes or partitioning strategies that will improve your server's query performance.  
  
 You can create a workload by using one of the following methods.  
  
-   Use the [Query Store](<../../Query_Store/how_query_store_collects_data.md>) as a workload. By doing this, you can avoid having to manually create a workload. For more information, see [Tuning Database Using Workload From Query Store](<../../Query_Store/tuning_database_using_workload_from_query_sto.md>).  

      ||  
      |-|  
      |**Applies to**: SQL Server 2016 (13.x) and later.|  

  
-   Use the plan cache as a workload. By doing this, you can avoid having to manually create a workload. For more information, see [Tune a Database](#Tune) later in this article.  
  
-   Use the Query Editor in SQL Server Management Studio or your favorite text editor to manually create Transact-SQL script workloads.  
  
-   Use SQL Server Profiler to create trace file or trace table workloads  
  
    > **Note**
    >  When using a trace table as a workload, that table must exist on the same server where Database Engine Tuning Advisor is tuning. If you create the trace table on a different server, then move it to the server where Database Engine Tuning Advisor is tuning.  
  
-   Workloads can also be embedded in an XML input file, where you can also specify a weight for each event. For more information about specifying embedded workloads, see [Create an XML Input File](#XMLInput) later in this article.  
  
###  <a name="SSMS"></a> To create Transact-SQL script workloads  
  
1.  Launch the Query Editor in SQL Server Management Studio. For more information, see [Query and Text Editors &#40;SQL Server Management Studio&#41;](https://learn.microsoft.com/en-us/ssms/f1-help/database-engine-query-editor-sql-server-management-studio).  
  
2.  Type your Transact-SQL script into the Query Editor. This script should contain a set of Transact-SQL statements that execute against the database or databases that you want to tune.  
  
3.  Save the file with a **.sql** extension. The Database Engine Tuning Advisor GUI and the command-line **dta** utility can use this Transact-SQL script as a workload.  
  
###  <a name="Profiler"></a> To create trace file and trace table workloads  
  
1.  Launch SQL Server Profiler by using one of the following methods:  
  
    -   On the **Start** menu, point to **All Programs**, **Microsoft SQL Server**, **Performance Tools**, and then select **SQL Server Profiler**.  
  
    -   In SQL Server Management Studio, select the **Tools** menu, and then select **SQL Server Profiler**.  
  
2.  Create a trace file or table as described in the following procedures that uses the SQL Server Profiler **Tuning** template:  
  
    -   [Create a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/create-a-trace-sql-server-profiler)  
  
    -   [Save Trace Results to a File &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/save-trace-results-to-a-file-sql-server-profiler)  
  
         Database Engine Tuning Advisor assumes that the workload trace file is a rollover file. For more information about rollover files, see [Limit Trace File and Table Sizes](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/limit-trace-file-and-table-sizes).  
  
    -   [Save Trace Results to a Table &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/save-trace-results-to-a-table-sql-server-profiler)  
  
         Make sure that tracing has stopped before using a trace table as a workload.  
  
 We recommend that you use the SQL Server Profiler Tuning template for capturing workloads for Database Engine Tuning Advisor.  
  
 If you want to use your own template, ensure that the following trace events are captured:  
  
-   **RPC:Completed**  
  
-   **SQL:BatchCompleted**  
  
-   **SP:StmtCompleted**  
  
 You can also use the **Starting** versions of these trace events. For example, **SQL:BatchStarting**. However, the **Completed** versions of these trace events include the **Duration** column, which allows Database Engine Tuning Advisor to more effectively tune the workload. Database Engine Tuning Advisor does not tune other types of trace events. For more information about these trace events, see [Stored Procedures Event Category](https://learn.microsoft.com/en-us/sql/relational-databases/event-classes/stored-procedures-event-category) and [TSQL Event Category](https://learn.microsoft.com/en-us/sql/relational-databases/event-classes/tsql-event-category). For information about using the SQL Trace stored procedures to create a trace file workload, see [Create a Trace &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/create-a-trace-transact-sql).  
  
### Trace File or Trace Table workloads that contain the loginname data column  
 Database Engine Tuning Advisor submits Showplan requests as part of the tuning process. When a trace table or file that contains the **LoginName** data column is consumed as a workload, Database Engine Tuning Advisor impersonates the user specified in **LoginName**. If this user has not been granted the SHOWPLAN permission, which enables the user to execute and produce Showplans for the statements contained in the trace, Database Engine Tuning Advisor will not tune those statements.  
  
##### To avoid granting the SHOWPLAN permission to each user specified in the LoginName column of the trace  
  
1.  Tune the trace file or table workload. For more information, see [Tune a Database](#Tune) later in this article.  
  
2.  Check the tuning log for statements that were not tuned due to inadequate permissions. For more information, see [View and Work with the Output from the Database Engine Tuning Advisor](<../view_and_work_with_the_output_from_the_databa/_index.md>).  
  
3.  Create a new workload by deleting the **LoginName** column from the events that were not tuned, and then save only the untuned events in a new trace file or table. For more information about deleting data columns from a trace, see [Specify Events and Data Columns for a Trace File &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/specify-events-and-data-columns-for-a-trace-file-sql-server-profiler) or [Modify an Existing Trace &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/modify-an-existing-trace-transact-sql).  
  
4.  Resubmit the new workload without the **LoginName** column to Database Engine Tuning Advisor.  
  
 Database Engine Tuning Advisor will tune the new workload because login information is not specified in the trace. If the **LoginName** does not exist for a statement, Database Engine Tuning Advisor tunes that statement by impersonating the user who started the tuning session (a member of either the **sysadmin** fixed server role or the **db_owner** fixed database role).
