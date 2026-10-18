---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/view_and_work_with_the_output_from_the_databa/05_User_Interface_Descriptions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-and-work-with-the-output-from-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View and Work with the Output from the Database Engine Tuning Advisor (DTA) - User Interface Descriptions

[← Review, Evaluate, and Clone Tuning Sessions](<04_Review_Evaluate_and_Clone_Tuning_S.md>) · [overview ↑](<_index.md>) · section 5/5 of [View and Work with the Output from the Database Engine Tuning Advisor (DTA)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about how to use the summaries, recommendations, reports, and tuning logs that the Database Engine Tuning Advisor creates in your SQL Server installation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-and-work-with-the-output-from-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-and-work-with-the-output-from-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Sessions Monitor  
 **Session Monitor** displays information about sessions that are opened in the Database Engine Tuning Advisor. To display information about the session in the property window, select a session name in **Session Monitor**.  
  
### Recommendations Tab  
 The **Recommendations** tab appears after Database Engine Tuning Advisor completes analysis of a workload. This grid contains the recommendations for each object considered. Partition recommendations, if any, are presented in the upper grid, and the index recommendations are presented in the lower grid. The grids do not appear if there are no recommendations.  
  
 The **Definition** column contains the definition of the recommended partition or index as a hyperlink. This column is usually too narrow to see the entire definition. Click the hyperlink to display a dialog box containing the full definition and the **Copy to Clipboard** button.  
  
#### Partition Recommendations  
 **Database Name**  
 The database containing the objects recommended to be modified.  
  
 **Recommendation**  
 The action recommended to improve performance. Possible values are Create and Drop.  
  
 **Target of Recommendation**  
 The partition function or scheme affected by the recommendation. The icon in this column reflects the recommendation to drop or add the **Target of Recommendation** and whether it is a partition function or scheme.  
  
 **Details**  
 A description of the **Target of Recommendation**. Possible values include a range for partition functions, or blank for partition schemes.  
  
 **No. of Partitions**  
 The number of partitions defined by the recommended partitioning functions. When this function is used with a scheme and then applied to a table, the data in the table is divided into that many partitions.  
  
 **Definition**  
 The definition of the **Target of Recommendation**. Click the column to open the SQL Script Preview dialog box, with a script for the recommended action.  
  
##### Index Recommendations  
 **Database Name**  
 The database containing the objects recommended to be modified.  
  
 **Object Name**  
 The table related to the recommendation.  
  
 **Recommendation**  
 The action recommended to improve performance. Possible values are Create and Drop.  
  
 **Target of Recommendation**  
 The index or view affected by the recommendation. The icon in this column reflects the recommendation to drop or add the **Target of Recommendation**.  
  
 **Details**  
 A description of the **Target of Recommendation**. Possible values include clustered, indexed view, or blank indicating a nonclustered index. Also indicates whether the index is unique.  
  
 **Partition Scheme**  
 The partition scheme is provided in this column if partitioning is recommended.  
  
 **Size (KB)**  
 The expected size of the new object that is being recommended. If this column is blank, click **See Reports for sizes of existing objects**.  
  
 **Definition**  
 The definition of the **Target of Recommendation**. Click the column to open the SQL Script Preview dialog box, with a script for the recommended action.  
  
 **Show existing objects**  
 Select to show all existing objects in the grid, even if no recommendations related to the objects are made by Database Engine Tuning Advisor.  
  
 **See Reports for sizes of existing objects**  
 Select to view reports that provide the size of existing objects in the recommendations grid.  
  
### Actions Menu/Apply Recommendations Options  
 After a workload has been analyzed and recommendations have been presented, on the **Actions** menu, click **Apply Recommendations** to open the **Apply Recommendations** dialog box.  
  
 **Apply now**  
 Generate a script for the recommendations, and runs the script to implement the recommendations.  
  
 **Schedule for later**  
 Generate a script for the recommendations, and save the actions as a SQL Server Agent job.  
  
 **Date**  
 Specify the date you want to run the SQL Server Agent job to apply the recommendations.  
  
 **Time**  
 Specify the time you want to run the SQL Server Agent job to apply the recommendations.  
  
### Reports Tab Options  
 The **Reports** tab appears after Database Engine Tuning Advisor completes analysis of a workload.  
  
 **Tuning Summary**  
 Displays a summary of the Database Engine Tuning Advisor recommendations.  
  
 **Date**  
 The date that Database Engine Tuning Advisor created the report.  
  
 **Time**  
 The time that Database Engine Tuning Advisor created the report.  
  
 **Server**  
 The server that was the target of the Database Engine Tuning Advisor workload.  
  
 **Databases to tune**  
 The database affected by Database Engine Tuning Advisor recommendations.  
  
 **Workload file**  
 Appears when the workload is a file.  
  
 **Workload table**  
 Appears when the workload is a SQL Server table.  
  
 **Workload**  
 Appears when the workload has been imported from the Query Editor in SQL Server Management Studio.  
  
 **Maximum tuning time**  
 The maximum time configured to be available for the Database Engine Tuning Advisor analysis.  
  
 **Time taken for tuning**  
 The time actually used by Database Engine Tuning Advisor to analyze the workload.  
  
 **Expected percentage improvement**  
 The percentage improvement expected with the target workload if all Database Engine Tuning Advisor recommendations are implemented.  
  
 **Maximum space for recommendation (MB)**  
 The maximum space considered for the recommendations. This value is configured before the analysis is made, using the **Advanced Options** button, on the **Tuning Options** tab.  
  
 **Space used currently (MB)**  
 The space currently used by indexes in the database analyzed.  
  
 **Space used by recommendation (MB)**  
 The approximate space expected to be used by indexes if all the Database Engine Tuning Advisor recommendations are implemented.  
  
 **Number of events in workload**  
 Number of events contained in the workload.  
  
 **Number of events tuned**  
 Number of events in the workload that were tuned. If an event cannot be tuned, it is listed in the tuning log, which is available on the **Progress** tab.  
  
 **Number of statements tuned**  
 Number of statements in the workload that were tuned. If a statement cannot be tuned, it is listed in the tuning log which is available on the **Progress** tab.  
  
 **Percent SELECT statements in the tuned set**  
 Percentage of tuned statements that are SELECT statements. Only appears if there are SELECT statements that have been tuned.  
  
 **Percent UPDATE statements in the tuned set**  
 Percentage of tuned statements that are UPDATE statements. Only appears if there are UPDATE statements that have been tuned.  
  
 **Number of indexes recommended to be [created | dropped]**  
 Recommended number of indexes to be created or dropped on the tuned database. Only appears if indexes are part of the recommendation.  
  
 **Number of indexes on views recommended to be [created | dropped]**  
 Recommended number of indexes on views to be created or dropped on the tuned database. Only appears if indexes on views are part of the recommendation.  
  
 **Number of statistics recommended to be created**  
 Recommended number of statistics to be created on the tuned database. Only appears if statistics are recommended.  
  
 **Select Report**  
 See the details of the selected report. The columns in the grid vary with each report.

## Related content

- [Start and use the Database Engine Tuning Advisor](<../start_and_use_the_database_engine_tuning_advi/_index.md>)
- [dta utility](https://learn.microsoft.com/en-us/sql/tools/dta/dta-utility)
