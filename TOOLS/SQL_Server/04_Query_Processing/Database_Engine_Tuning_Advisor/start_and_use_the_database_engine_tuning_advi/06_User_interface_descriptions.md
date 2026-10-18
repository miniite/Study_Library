---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/start_and_use_the_database_engine_tuning_advi/06_User_interface_descriptions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and use the Database Engine Tuning Advisor - User interface descriptions

[← Create an XML input file](<05_Create_an_XML_input_file.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Start and use the Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to start and use Database Engine Tuning Advisor in SQL Server to create workloads, tune databases, and create XML input files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Tools menu/options page  
 Use this dialog box to specify general configuration parameters for the Database Engine Tuning Advisor.  
  
 **On startup**  
 Specify what Database Engine Tuning Advisor should do when it is started: open without a database connection, show a **New Connection** dialog box, show a new session, or load the last loaded session.  
  
 **Change font**  
 Specify the display font used by Database Engine Tuning Advisor tables.  
  
 **Number of items in most recently used lists**  
 Specify the number of sessions or files to display under **Recent Sessions** or **Recent Files** in the **File** menu.  
  
 **Remember my last tuning options**  
 Retain tuning options between sessions. Selected by default. Clear this check box to always start with the Database Engine Tuning Advisor defaults.  
  
 **Ask before permanently deleting sessions**  
 Display a confirmation dialog box before deleting sessions.  
  
 **Ask before stopping session analysis**  
 Display a confirmation dialog box before stopping analysis of a workload.  
  
#### General tab options  
 You must configure the fields in the **General** tab before starting a tuning session. You do not have to modify the settings of the **Tuning Options** tab before starting a tuning session.  
  
 **Session name**  
 Specify a name for the session. The session name associates a name with a tuning session. You can refer to this name to review the tuning session later.  
  
 **File**  
 Specify a .sql script or trace file for a workload. Specify the path and filename in the associated text box. Database Engine Tuning Advisor assumes that the workload trace file is a rollover file. For more information about rollover files, see [Limit Trace File and Table Sizes](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/limit-trace-file-and-table-sizes).  
  
 **Table**  
 Specify a trace table for a workload. Specify the fully qualified name of the trace table in the associated text box as follows:  
  
```syntaxsql  
database_name.owner_name.table_name  
```  
  
-   Make sure that tracing has stopped before using a trace table as a workload.  
  
-   The trace table must exist on the same server that Database Engine Tuning Advisor is tuning. If you create the trace table on a different server, then move it to the server that Database Engine Tuning Advisor is tuning.  
  
 **Plan Cache**  
 Specify the plan cache as a workload. By doing this, you can avoid having to manually create a workload. Database Engine Tuning Advisor selects the top 1,000 events to use for analysis.  
  
 **Xml**  
 This does not appear unless you import a workload query from SQL Server Management Studio.  
  
 To import a workload query from SQL Server Management Studio:  
  
1.  Type a query into Query Editor and highlight it.  
  
2.  Right-click the highlighted query and select **Analyze Query in Database Engine Tuning Advisor**.  
  
 **Browse for a workload [file or table]**  
 When **File** or **Table** is selected as the workload source, use this browse button to select the target.  
  
 **Preview the XML workload**  
 View an XML-formatted workload that has been imported from SQL Server Management Studio.  
  
 **Database for workload analysis**  
 Specify the first database to which Database Engine Tuning Advisor connects when tuning a workload. After tuning begins, Database Engine Tuning Advisor connects to the databases specified by the `USE DATABASE` statements contained in the workload.  
  
 **Select databases and tables to tune**  
 Specify the databases and tables to be tuned. To specify all of the databases, select the check box in the **Name** column heading. To specify certain databases, select the check box next to the database name. By default, all of the tables for selected databases are automatically included in the tuning session. To exclude tables, select the arrow in the **Selected Tables** column, and then clear the check boxes next to the tables that you do not want to tune.  
  
 **Selected Tables** down arrow  
 Expand the tables list to allow selecting individual tables for tuning.  
  
 **Save tuning log**  
 Create a log and record errors during the session.  
  
> **Note**
>  Database Engine Tuning Advisor does not automatically update the rows information for the tables displayed on the **General** tab. Instead it relies upon the metadata in the database. If you suspect that the rows information is outdated, run the DBCC UPDATEUSAGE command for the relevant objects.  
  
##### Tuning tab options  
 Use the **Tuning Options** tab to modify default settings of general tuning options. You do not have to modify the settings of the **Tuning Options** tab before starting a tuning session.  
  
 **Limit tuning time**  
 Limits the time for the current tuning session. Providing more time for turning improves the quality of the recommendations. To ensure the best recommendations, do not select this option.  
  
> **Note**
> Database Engine Tuning Advisor consumes system resources during analysis. Use **Limit tuning time** to stop tuning before periods of anticipated heavy workload on the server being tuned.  
  
 **Advanced Options**  
 Use the **Advanced Tuning Options** dialog box to configure the maximum space, maximum key columns, and online index recommendations.  
  
 **Define max. space for recommendations (MB)**  
 Type the maximum amount of space to be used by physical design structures recommended by Database Engine Tuning Advisor.  
  
 If no value is entered here, Database Engine Tuning Advisor assumes the smaller of the following space limits:  
  
-   Three times the current raw data size, which includes the total size of heaps and clustered indexes on tables in the database.  
  
-   The free space on all attached disk drives plus the raw data size.  
  
 **Include plan cache events from all databases**  
 Specify that plan cache events from all databases are analyzed.  
  
 **Max. columns per index**  
 Specify the maximum number of columns to include in any index. The default is 1023.  
  
 **All recommendations are offline**  
 Generate the best recommendations possible, but do not recommend that any physical design structures be created online.  
  
 **Generate online recommendations where possible**  
 When creating Transact-SQL statements to implement the recommendations, choose methods that can be implemented with the server online, even if a faster offline method is available.  
  
 **Generate only online recommendations**  
 Only make recommendations that allow the server to stay online.  
  
 **Stop at**  
 Provide the date and time when Database Engine Tuning Advisor should stop.  
  
 **Indexes and indexed views**  
 Check this box to include recommendations for adding clustered indexes, nonclustered indexes, and indexed views.  
  
 **Indexed views**  
 Only include recommendations for adding indexed views. Clustered and nonclustered indexes will not be recommended.  
  
 **Include filtered indexes**  
 Include recommendations for adding filtered indexes. This option is available if you select one of these physical design structures: **Indexes and indexed views**, **Indexes**, or **Nonclustered indexes**.  
  
 **Indexes**  
 Only include recommendations for adding clustered and nonclustered indexes. Indexed views will not be recommended.  
  
 **Nonclustered indexes**  
 Include recommendations for only nonclustered indexes. Clustered indexes and indexed views will not be recommended.  
  
 **Evaluate utilization of existing PDS only**  
 Evaluate the effectiveness of the current indexes but do not recommend additional indexes or indexed views.  
  
 **No partitioning**  
 Do not recommend partitioning.  
  
 **Full partitioning**  
 Include recommendations for partitioning.  
  
 **Aligned partitioning**  
 New recommended partitions will be aligned to make partitions easy to maintain.  
  
 **Do not keep any existing PDS**  
 Recommend dropping unnecessary existing indexes, views, and partitioning. If an existing physical design structure (PDS) is useful to the workload, Database Engine Tuning Advisor does not recommend dropping it.  
  
 **Keep indexes only**  
 Keep all existing indexes but recommend dropping unnecessary indexed views, and partitioning.  
  
 **Keep all existing PDS**  
 Keep all existing indexes, indexed views, and partitioning.  
  
 **Keep clustered indexes only**  
 Keep all existing clustered indexes but recommend dropping unnecessary indexed views, partitions, and nonclustered indexes.  
  
 **Keep aligned partitioning**  
 Keep partitioning structures that are currently aligned, but recommend dropping unnecessary indexed views, indexes, and non-aligned partitioning. Any additional partitioning recommended will align with the current partitioning scheme.  
  
###### Progress tab options  
 The **Progress** tab of Database Engine Tuning Advisor appears after Database Engine Tuning Advisor begins analyzing a workload.  
  
 If you want to stop the tuning session after it has started, choose one of the following options on the **Actions** menu:  
  
-   **Stop Analysis (With Recommendations)** stops the tuning session and prompts you to decide whether you want Database Engine Tuning Advisor to generate recommendations based on the analysis done up to this point.  
  
-   **Stop Analysis** stops the tuning session without generating any recommendations.  
  
 **Tuning Progress**  
 Indicates the current status of the progress. Contains the number of actions performed, and the number of error, success, and warning messages received.  
  
 **Details**  
 Contains an icon indicating status.  
  
 **Action**  
 Displays the steps being performed.  
  
 **Status**  
 Displays the status of the action step.  
  
 **Message**  
 Contains any messages returned by the action steps.  
  
 **Tuning Log**  
 Contains information regarding this tuning session. To print this log, right-click the log, and then select **Print**.
