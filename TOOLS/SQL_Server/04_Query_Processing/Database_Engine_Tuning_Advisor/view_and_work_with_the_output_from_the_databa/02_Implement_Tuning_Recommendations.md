---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/view_and_work_with_the_output_from_the_databa/02_Implement_Tuning_Recommendations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-and-work-with-the-output-from-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View and Work with the Output from the Database Engine Tuning Advisor (DTA) - Implement Tuning Recommendations

[← View Tuning Output](<01_View_Tuning_Output.md>) · [Perform Exploratory Analysis →](<03_Perform_Exploratory_Analysis.md>) · section 2/5 of [View and Work with the Output from the Database Engine Tuning Advisor (DTA)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about how to use the summaries, recommendations, reports, and tuning logs that the Database Engine Tuning Advisor creates in your SQL Server installation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-and-work-with-the-output-from-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-and-work-with-the-output-from-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can implement the Database Engine Tuning Advisor recommendations manually or automatically as part of the tuning session. If you want to examine the tuning results first before implementing them, use the Database Engine Tuning Advisor GUI. You can then use SQL Server Management Studio to manually run the Transact-SQL scripts that Database Engine Tuning Advisor generates as a result of analyzing a workload to implement the recommendations. If you do not need to examine the results before implementing them, you can use the **-a** option with the **dta** command prompt utility. This causes the utility to automatically implement the tuning recommendations after it analyzes your workload. The following procedures explain how to use both Database Engine Tuning Advisor interfaces to implement tuning recommendations.  
  
#### To manually implement tuning recommendations with the Database Engine Tuning Advisor GUI  
  
1.  Tune a database using the Database Engine Tuning Advisor GUI or the **dta** command prompt utility. For more information, see [Start and Use the Database Engine Tuning Advisor](<../start_and_use_the_database_engine_tuning_advi/_index.md>). If you want to use an existing tuning session, skip this step and proceed to Step 2.  
  
2.  Start the Database Engine Tuning Advisor GUI. For more information, see [Start and Use the Database Engine Tuning Advisor](<../start_and_use_the_database_engine_tuning_advi/_index.md>). If you want to implement tuning recommendations for an existing tuning session, open it by double-clicking the session name in **Session Monitor**.  
  
3.  After the new tuning session has finished, or after the tool has loaded the existing session, click **Apply Recommendations** on the **Actions** menu.  
  
4.  In the **Apply Recommendations** dialog box choose from **Apply now** or **Schedule for later**. If you choose **Schedule for later**, select the appropriate date and time.  
  
5.  Click **OK** to apply the recommendations.  
  
#### To automatically implement tuning recommendations using the dta command prompt utility  
  
1.  Determine the database features (indexes, indexed views, partitioning) you want Database Engine Tuning Advisor to consider adding, removing, or retaining during analysis.  
  
     Keep the following considerations in mind before you begin tuning:  
  
    -   When using a trace table as a workload, that table must exist on the same server where Database Engine Tuning Advisor is tuning. If you create the trace table on a different server, move it to the server where Database Engine Tuning Advisor is tuning.  
  
    -   If a tuning session continues running longer than you had anticipated it would run, you can press CTRL+C to end the tuning session. Pressing CTRL+C under these circumstances forces **dta** to produce the best recommendation possible based on how much of the workload it has consumed, and does not waste the time that the tool has already used to tune the workload.  
  
2.  From a command prompt, enter the following:  
  
    ```  
    dta -E -D DatabaseName -if WorkloadFile -s SessionName -a  
    ```  
  
     where **-E** specifies that your tuning session uses a trusted connection (instead of a login ID and password), **-D** specifies the name of the database you want to tune or a comma-delimited list of multiple databases that the workload uses, **-if** specifies the name and path to a workload file, **-s** specifies a name for your tuning session, and **-a** specifies that you want the **dta** command prompt utility to automatically apply the tuning recommendations after the workload is analyzed without prompting you. For more information about using the **dta** command prompt utility to tune databases, see [Start and Use the Database Engine Tuning Advisor](<../start_and_use_the_database_engine_tuning_advi/_index.md>).  
  
3.  Press ENTER.
