---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/start_and_use_the_database_engine_tuning_advi/04_Tune_a_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and use the Database Engine Tuning Advisor - Tune a database

[← Create a workload](<03_Create_a_workload.md>) · [Create an XML input file →](<05_Create_an_XML_input_file.md>) · section 4/7 of [Start and use the Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to start and use Database Engine Tuning Advisor in SQL Server to create workloads, tune databases, and create XML input files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To tune a database, you can use the Database Engine Tuning Advisor GUI or the **dta** utility.  
  
> **Note**
>  Make sure that tracing has stopped before using a trace table as a workload for Database Engine Tuning Advisor. Database Engine Tuning Advisor does not support using a trace table to which trace events are still being written as a workload.  
  
### Use the Database Engine Tuning Advisor graphical user interface  
 On the Database Engine Tuning Advisor GUI, you can tune a database by using the plan cache, workload files, or workload tables. You can use the Database Engine Tuning Advisor GUI to easily view the results of your current tuning session and results of previous tuning sessions. For information about user interface options, see [User Interface Descriptions](#UI) later in this article. For more information about working with the output after you tune a database, see [View and Work with the Output from the Database Engine Tuning Advisor](<../view_and_work_with_the_output_from_the_databa/_index.md>).  

####  <a name="PlanCache"></a> To tune a database by using the Query Store
See [Tuning Database Using Workload from Query Store](<../../Query_Store/tuning_database_using_workload_from_query_sto.md>) for more information.
  
####  <a name="PlanCache"></a> To tune a database by using the plan cache  
  
1.  Launch Database Engine Tuning Advisor, and log into an instance of SQL Server. For more information, see [Start the Database Engine Tuning Advisor](#Start) earlier in this article.  
  
2.  On the **General** tab, type a name in **Session name** to create a new tuning session. You must configure the fields in the **General** tab before starting a tuning session. It is not necessary to modify the settings of the **Tuning Options** tab before starting a tuning session.  
  
3.  Select **Plan Cache** as the workload option. Database Engine Tuning Advisor selects the top 1,000 events from the plan cache to use for analysis.  
  
4.  Select the database or databases that you want to tune, and optionally from **Selected Tables**, choose one or more tables from each database. To include cache entries for all databases, from **Tuning Options**, select **Advanced Options** and then check **Include plan cache events from all databases**.  
  
5.  Check **Save tuning log** to save a copy of the tuning log. Clear the check box if you do not want to save a copy of the tuning log.  
  
     You can view the tuning log after analysis by opening the session and selecting the **Progress** tab.  
  
6.  Click the **Tuning Options** tab and select from the options listed there.  
  
7.  Click **Start Analysis**.  
  
     If you want to stop the tuning session after it has started, choose one of the following options on the **Actions** menu:  
  
    -   **Stop Analysis (With Recommendations)** stops the tuning session and prompts you to decide whether you want Database Engine Tuning Advisor to generate recommendations based on the analysis done up to this point.  
  
    -   **Stop Analysis** stops the tuning session without generating any recommendations.  
  
> **Note**
>  Pausing Database Engine Tuning Advisor is not supported. If you select the **Start Analysis** toolbar button after selecting either the **Stop Analysis** or **Stop Analysis (With Recommendations)** toolbar buttons, Database Engine Tuning Advisor starts a new tuning session.  
  
#### To tune a database using a workload file or table as input  
  
1.  Determine the database features (indexes, indexed views, partitioning) you want Database Engine Tuning Advisor to consider adding, removing, or retaining during analysis.  
  
2.  Create a workload. For more information, see [Create a Workload](#Create) earlier in this article.  
  
3.  Launch Database Engine Tuning Advisor, and log into an instance of Microsoft SQL Server. For more information, see [Start the Database Engine Tuning Advisor](#Start) earlier in this article.  
  
4.  On the **General** tab, type a name in **Session name** to create a new tuning session.  
  
5.  Choose either a **Workload File** or **Table** and type either the path to the file, or the name of the table in the adjacent text box.  
  
     The format for specifying a table is  
  
    ```syntaxsql  
    database_name.schema_name.table_name  
    ```  
  
     To search for a workload file or table, select **Browse**. Database Engine Tuning Advisor assumes that workload files are rollover files. For more information about rollover files, see [Limit Trace File and Table Sizes](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/limit-trace-file-and-table-sizes).  
  
     When using a trace table as a workload, that table must exist on the same server that Database Engine Tuning Advisor is tuning. If you create the trace table on a different server, move it to the server that Database Engine Tuning Advisor is tuning before using it as your workload.  
  
6.  Select the databases and tables against which you wish to run the workload that you selected in step 5. To select the tables, select the **Selected Tables** arrow.  
  
7.  Check **Save tuning log** to save a copy of the tuning log. Clear the check box if you do not want to save a copy of the tuning log.  
  
     You can view the tuning log after analysis by opening the session and selecting the **Progress** tab.  
  
8.  Click the **Tuning Options** tab and select from the options listed there.  
  
9. Click the **Start Analysis** button in the toolbar.  
  
     If you want to stop the tuning session after it has started, choose one of the following options on the **Actions** menu:  
  
    -   **Stop Analysis (With Recommendations)** stops the tuning session and prompts you to decide whether you want Database Engine Tuning Advisor to generate recommendations based on the analysis done up to this point.  
  
    -   **Stop Analysis** stops the tuning session without generating any recommendations.  
  
> **Note**
>  Pausing Database Engine Tuning Advisor is not supported. If you select the **Start Analysis** toolbar button after selecting either the **Stop Analysis** or **Stop Analysis (With Recommendations)** toolbar buttons, Database Engine Tuning Advisor starts a new tuning session.  
  
###  <a name="dta"></a> Use the dta utility  
 The [dta utility](https://learn.microsoft.com/en-us/sql/tools/dta/dta-utility) provides a command prompt executable file that you can use to tune databases. It enables you to use Database Engine Tuning Advisor functionality in batch files and scripts. The **dta** utility takes plan cache entries, trace files, trace tables, and Transact-SQL scripts as workloads. It also takes XML input that conforms to the Database Engine Tuning Advisor XML schema, which is available at this [Microsoft Web site](https://go.microsoft.com/fwlink/?linkid=43100).  
  
 Consider the following before you begin tuning a workload with the **dta** utility:  
  
-   When using a trace table as a workload, that table must exist on the same server that Database Engine Tuning Advisor is tuning. If you create the trace table on a different server, then move it to the server that Database Engine Tuning Advisor is tuning.  
  
-   Make sure that tracing has stopped before using a trace table as a workload for Database Engine Tuning Advisor. Database Engine Tuning Advisor does not support using a trace table to which trace events are still being written as a workload.  
  
-   If a tuning session continues running longer than you had anticipated it would run, you can press CTRL+C to stop the tuning session and generate recommendations based on the analysis **dta** has completed up to this point. You will be prompted to decide whether you want to generate recommendations or not. Press CTRL+C again to stop the tuning session without generating recommendations.  
  
 For more information about **dta** utility syntax and examples, see [dta utility](https://learn.microsoft.com/en-us/sql/tools/dta/dta-utility).  
  
#### To tune a database by using the plan cache  
  
1.  Specify the **-ip** option. The top 1,000 plan cache events for the selected databases are analyzed.  
  
     From a command prompt, enter the following:  
  
    ```console  
    dta -E -D DatabaseName -ip -s SessionName  
    ```  
  
2.  To modify the number of events to use for analysis, specify the **-n** option. The following example increases the number of cache entries to 2,000.  
  
    ```console  
    dta -E -D DatabaseName -ip -n 2000-s SessionName1  
    ```  
  
3.  To analyze events for all databases in the instance, specify the **-ipf** option.  
  
    ```console  
    dta -E -D DatabaseName -ip -ipf -n 2000 -s SessionName2  
    ```  
  
#### To tune a database by using a workload and dta utility default settings  
  
1.  Determine the database features (indexes, indexed views, partitioning) you want Database Engine Tuning Advisor to consider adding, removing, or retaining during analysis.  
  
2.  Create a workload. For more information, see [Create a Workload](#Create) earlier in this article.  
  
3.  From a command prompt, enter the following:  
  
    ```console  
    dta -E -D DatabaseName -if WorkloadFile -s SessionName  
    ```  
  
     where `-E` specifies that your tuning session uses a trusted connection (instead of a login ID and password), `-D` specifies the name of the database you want to tune. By default, the utility connects to the default instance of SQL Server on the local computer. (Use the `-S` option to specify a remote database as shown in the following procedure, or to specify a named instance.) The `-if` option specifies the name and path to a workload file (which can be a Transact-SQL script or a trace file), and `-s` specifies a name for your tuning session.  
  
     The four options shown here (database name, workload, connection type, and session name) are mandatory.  
  
#### To tune a remote database or a named instance for a specific duration  
  
1.  Determine the database features (indexes, indexed views, partitioning) you want Database Engine Tuning Advisor to consider adding, removing, or retaining during analysis.  
  
2.  Create a workload. For more information, see [Create a Workload](#Create) earlier in this article.  
  
3.  From a command prompt, enter the following:  
  
    ```console  
    dta -S ServerName\Instance -D DatabaseName -it WorkloadTableName   
    -U LoginID -P Password -s SessionName -A TuningTimeInMinutes  
    ```  
  
     where `-S` specifies a remote server name and instance (or a named instance on the local server) and `-D` specifies the name of the database you want to tune. The `-it` option specifies the name of the workload table, `-U` and `-P` specify the login ID and password to the remote database, `-s` specifies the tuning session name, and `-A` specifies the tuning session duration in minutes. By default, the **dta** utility uses an 8-hour tuning duration. If you would like Database Engine Tuning Advisor to tune a workload for an unlimited amount of time, specify **0** (zero) with the `-A` option.  
  
#### To tune a database using an XML input file  
  
1.  Determine the database features (indexes, indexed views, partitioning) you want Database Engine Tuning Advisor to consider adding, removing, or retaining during analysis.  
  
2.  Create a workload. For more information, see [Create a Workload](#Create) earlier in this article.  
  
3.  Create an XML input file. For more information, see [Create XML Input Files](#XMLInput) later in this article.  
  
4.  From a command prompt, enter the following:  
  
    ```console  
    dta -E -S ServerName\Instance -s SessionName -ix PathToXMLInputFile  
    ```  
  
     where `-E` specifies a trusted connection, `-S` specifies a remote server and instance, or a named instance on the local server, `-s` specifies a tuning session name, and `-ix` specifies the XML input file to use for the tuning session.  
  
5.  After the utility finishes tuning the workload, you can view the results of tuning sessions with the Database Engine Tuning Advisor GUI. As an alternative, you can also specify that the tuning recommendations be written to an XML file with the **-ox** option. For more information, see [dta utility](https://learn.microsoft.com/en-us/sql/tools/dta/dta-utility).
