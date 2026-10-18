---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/08_Query_history_system_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Query history system table schema - Understanding query\_source column

[← Query history system table schema - Understanding scan metrics](<07_Query_history_system_table_schema.md>) · [overview ↑](<_index.md>) · section 8/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `query_source` column contains a set of unique identifiers of Azure Databricks entities involved in the statement execution.

If the `query_source` column contains multiple IDs, it means the statement execution was triggered by multiple entities. For example, a job result may trigger an alert that calls a SQL query. In this example, all three IDs will be populated within `query_source`. The values of this column are not sorted by execution order.

Possible query sources are:

- **alert\_id**: Statement triggered from an [alert](<../../09_Data_warehousing/alerts.md>)
- **sql\_query\_id**: Statement executed from within this [SQL editor](<../../09_Data_warehousing/sql_editor.md>) session
- **dashboard\_id**: Statement executed from a [dashboard](<../../16_Business_intelligence/dashboards.md>)
- **genie\_space\_id**: Statement executed from a [Genie Agent](<../../11_Genie/genie_agents.md>)
- **notebook\_id**: Statement executed from a [notebook](<../../20_Notebooks/notebooks.md>)
- **job\_info.job\_id**: Statement executed within a [job](<../../07_Data_Engineering/jobs.md>)
- **job\_info.job\_run\_id**: Statement executed from a [job run](https://docs.databricks.com/api/workspace/jobs/getrun)
- **job\_info.job\_task\_run\_id**: Statement executed within a [job task run](<../../07_Data_Engineering/run_job.md>)

#### Valid combinations of query\_source

The following examples show how the `query_source` column is populated depending on how the query is run:

- Queries executed during a job run include a populated `job_info` struct:

  `{`  
  `alert_id: null,`  
  `sql_query_id: null,`  
  `dashboard_id: null,`  
  `notebook_id: null,`  
  `job_info: {`  
   `job_id: 64361233243479,`  
   `job_run_id: null,`  
   `job_task_run_id: 110378410199121`  
  `},`  
  `legacy_dashboard_id: null,`  
  `genie_space_id: null`  
  `}`
- Queries from alerts include a `sql_query_id` and `alert_id`:

  `{`  
  `alert_id: e906c0c6-2bcc-473a-a5d7-f18b2aee6e34,`  
  `sql_query_id: 7336ab80-1a3d-46d4-9c79-e27c45ce9a15,`  
  `dashboard_id: null,`  
  `notebook_id: null,`  
  `job_info: null,`  
  `legacy_dashboard_id: null,`  
  `genie_space_id: null`  
  `}`
- Queries from dashboards include a `dashboard_id`, but no `job_info`:

  `{`  
  `alert_id: null,`  
  `sql_query_id: null,`  
  `dashboard_id: 887406461287882,`  
  `notebook_id: null,`  
  `job_info: null,`  
  `legacy_dashboard_id: null,`  
  `genie_space_id: null`  
  `}`
