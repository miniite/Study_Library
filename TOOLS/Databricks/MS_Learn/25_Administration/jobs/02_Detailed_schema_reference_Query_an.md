---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/02_Detailed_schema_reference_Query_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Detailed schema reference - Query an SCD2 table

[← Requirements + Available jobs tables](<01_Requirements_Available_jobs_tables.md>) · [Detailed schema reference - Jobs table schema →](<03_Detailed_schema_reference_Jobs_tab.md>) · section 2/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Several system tables are slowly changing dimension tables (SCD2), including `jobs`, `job_tasks`, and `pipelines`. When a row changes, a new row is emitted with the updated values, so the table holds the full history of every entity. Deletions are recorded as a new row with `delete_time` populated, not by removing rows.

To find the current state of an entity in an SCD2 table, take the row with the most recent `change_time`, then exclude the rows that record a deletion:

```sql
-- Get the current state of every job, excluding deleted jobs
with latest AS (
  SELECT
    *,
    ROW_NUMBER() OVER(PARTITION BY workspace_id, job_id ORDER BY change_time DESC) as rn
  FROM
    system.lakeflow.jobs QUALIFY rn=1
)
SELECT * FROM latest WHERE delete_time IS NULL
```

Apply the `delete_time` filter after selecting the most recent row, as in the preceding example. Filtering `delete_time` in the same query that reads the table returns each deleted entity's last state before deletion instead of omitting the entity.

To adapt the query to another SCD2 table, replace the table name and partition by that table's entity key. For the tables on this page:

- `jobs`: `workspace_id`, `job_id`
- `job_tasks`: `workspace_id`, `job_id`, `task_key`
- `pipelines`: `workspace_id`, `pipeline_id`

The job run timeline, job task run timeline, and pipeline update timeline tables are immutable, so they need no deduplication.
