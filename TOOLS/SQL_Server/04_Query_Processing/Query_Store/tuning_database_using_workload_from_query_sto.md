---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/tuning_database_using_workload_from_query_sto"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/tuning-database-using-workload-from-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tuning Database Using Workload from Query Store with the Database Engine Tuning Advisor

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/tuning-database-using-workload-from-query-store)

<!-- explainer:start -->
> **From Microsoft Learn** - The Database Engine Tuning Advisor supports the option to use the Query Store to automatically select an appropriate workload for tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/tuning-database-using-workload-from-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/tuning-database-using-workload-from-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The [Query Store](<how_query_store_collects_data.md>) feature in SQL Server automatically captures a history of queries, plans, and runtime statistics, and persists this information in the database. The [Database Engine Tuning Advisor (DTA)](<../Database_Engine_Tuning_Advisor/database_engine_tuning_advisor/_index.md>) supports a new option to use the Query Store to automatically select an appropriate workload for tuning. For many users, this can take away the need to explicitly collect a workload for tuning. 

This feature is only available if the database has the Query Store feature turned on. For more information, see [Enabling the Query Store](<monitoring_performance_by_using_the_query_sto/_index.md>).
  
This feature is available with SQL Server Management Studio **v16.4** or higher. 
  
## How To Tune a Workload from Query Store in Database Engine Tuning Advisor GUI
From the DTA GUI, select the radio button **Query Store** in the **General** pane to enable this feature (see figure below).

![DTA workload from Query Store](<../../_media/dta_workload_from_query_store_70be97.gif>)
 
## How To Tune a Workload from Query Store in dta.exe command line Utility
From the command line (dta.exe), choose the **-iq** option to select the workload from Query Store. 

There are two additional options available via the command line that helps tune the behavior of DTA when selecting the workload from Query Store. These options not available via the GUI:
  1. **Number of workload events to tune**: This option, specified using **-n** command line argument, allows the user to control how many events from the Query Store are tuned. By default, DTA uses a value of 1000 for this option. DTA always chooses the most expensive events by total duration. 
  
  2. **Time windows of events to tune**: Since the Query Store may contain queries that have executed a long time ago, this option allows the user to specify a past time window (in hours) when a query must have executed for it to be considered by DTA for tuning. This option is specified using **-I** command line argument. 

See [dta Utility](https://learn.microsoft.com/en-us/sql/tools/dta/dta-utility) for more information.

## Difference between using workload from Query Store and Plan Cache 

The difference between the Query Store and Plan Cache options is that the former contains a longer history of queries that have executed against the database, persisted across server restarts. On the other hand, the Plan Cache only contains a subset of recently executed queries whose plans are cached in memory. When the server restarts, the entries in the Plan Cache are discarded.

## Related content

- [Database Engine Tuning Advisor](<../Database_Engine_Tuning_Advisor/database_engine_tuning_advisor/_index.md>)
- [Tutorial: Database Engine Tuning Advisor](https://learn.microsoft.com/en-us/sql/tools/dta/tutorial-database-engine-tuning-advisor)
- [How Query Store collects data](<how_query_store_collects_data.md>)
- [Best practices for monitoring workloads with Query Store](<best_practice_with_the_query_store/_index.md>)
