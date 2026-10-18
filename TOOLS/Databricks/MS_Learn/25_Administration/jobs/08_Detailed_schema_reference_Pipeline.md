---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/08_Detailed_schema_reference_Pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Detailed schema reference - Pipeline update timeline table schema

[← Detailed schema reference - Pipelines table schema](<07_Detailed_schema_reference_Pipeline.md>) · [Common join patterns →](<09_Common_join_patterns.md>) · section 8/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The pipeline update timeline table is immutable and complete at the time it is produced.

**Table path**: `system.lakeflow.pipeline_update_timeline`

| Column name | Data type | Description | Notes |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this pipeline belongs to |  |
| `workspace_id` | string | The ID of the workspace this pipeline belongs to |  |
| `pipeline_id` | string | The ID of the pipeline | Only unique within a single workspace |
| `update_id` | string | The ID of the pipeline update | Only unique within a single workspace |
| `update_type` | string | The type of the pipeline update | For possible values, see [Pipeline update type values](#pipeline-update-type) |
| `request_id` | string | The ID of the request. Helps to understand how many times an update had to be retried/restarted |  |
| `run_as_user_name` | string | The email of the user, the ID of the service principal, or group name whose permissions are used for the pipeline update |  |
| `trigger_type` | string | What triggered this update | For possible values, see [Pipeline trigger type values](#pipeline-trigger-type) |
| `trigger_details` | struct | The details of the pipeline's trigger | For possible values, see [Pipeline trigger type details](#pipeline-trigger-type-details) |
| `result_state` | string | The outcome of the pipeline update | For updates running across more than 1 hour hours that are split across multiple rows, this column is populated only in the row that represents the end of the update. For possible values, see [Pipeline result reference](#pipeline-result). |
| `compute` | struct | Details about the compute resource used in the pipeline update |  |
| `period_start_time` | timestamp | The start time for the pipeline update or for the hour. The value is stored as a UTC timestamp. | Timezone information is recorded at the end of the value with `+00:00` representing UTC. For details on how Databricks slices long runs into hourly intervals, see [timeline slicing logic](#run-timeline-slicing-logic). |
| `period_end_time` | timestamp | The end time for the pipeline update or for the hour. The value is stored as a UTC timestamp. | Timezone information is recorded at the end of the value with `+00:00` representing UTC. For details on how Databricks slices long runs into hourly intervals, see [timeline slicing logic](#run-timeline-slicing-logic). |
| `refresh_selection` | array | A list of tables to update without fullRefresh |  |
| `full_refresh_selection` | array | A list of tables to update with fullRefresh |  |
| `reset_checkpoint_selection` | array | A list of streaming flows to clear the checkpoints for |  |

#### Example query

```sql
-- This query gets the daily pipeline update count for a workspace for the last 7 days:
SELECT
    workspace_id,
    COUNT(DISTINCT update_id) as update_count,
    to_date(period_start_time) as date
FROM system.lakeflow.pipeline_update_timeline
WHERE
    period_start_time > CURRENT_TIMESTAMP() - INTERVAL 7 DAYS
GROUP BY ALL

-- This query returns the daily pipeline update count for a workspace for the last 7 days, distributed by the outcome of the pipeline update.
SELECT
    workspace_id,
    COUNT(DISTINCT update_id) as update_count,
    result_state,
    to_date(period_start_time) as date
FROM system.lakeflow.pipeline_update_timeline
WHERE
    period_start_time > CURRENT_TIMESTAMP() - INTERVAL 7 DAYS
  AND result_state IS NOT NULL
GROUP BY ALL

-- This query returns the average time of pipeline updates, measured in seconds. The records are organized by pipeline. A top 90 and a 95 percentile column show the average lengths of the pipeline's longest updates.
with pipeline_update_duration as (
    SELECT
      workspace_id,
      pipeline_id,
      update_id,
      CAST(SUM(period_end_time - period_start_time) AS LONG) as duration
    FROM
        system.lakeflow.pipeline_update_timeline
    WHERE
        period_start_time > CURRENT_TIMESTAMP() - INTERVAL 7 DAYS
    GROUP BY ALL
)
SELECT
    t1.workspace_id,
    t1.pipeline_id,
    COUNT(DISTINCT t1.update_id) as update_count,
    MEAN(t1.duration) as mean_seconds,
    AVG(t1.duration) as avg_seconds,
    PERCENTILE(t1.duration, 0.9) as p90_seconds,
    PERCENTILE(t1.duration, 0.95) as p95_seconds
FROM
    pipeline_update_duration t1
GROUP BY ALL
ORDER BY mean_seconds DESC
    LIMIT 100
```
