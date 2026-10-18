---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/07_Detailed_schema_reference_Pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Detailed schema reference - Pipelines table schema

[← Detailed schema reference - Job task run timeline table schema](<06_Detailed_schema_reference_Job_task.md>) · [Detailed schema reference - Pipeline update timeline table schema →](<08_Detailed_schema_reference_Pipeline.md>) · section 7/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `pipelines` table is a slowly changing dimension table (SCD2). When a row changes, a new row is emitted with the updated values, so the table contains the full history of each pipeline, including its creation, updates, and deletion. See [Query an SCD2 table](#scd2).

**Table path**: `system.lakeflow.pipelines`

| Column name | Data type | Description | Notes |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this pipeline belongs to |  |
| `workspace_id` | string | The ID of the workspace this pipeline belongs to |  |
| `pipeline_id` | string | The ID of the pipeline | Only unique within a single workspace |
| `pipeline_type` | string | The type of the pipeline | For possible values, see [Pipeline type values](#pipeline-type) |
| `name` | string | The user-supplied name of the pipeline |  |
| `created_by` | string | The email of the user, the ID of the service principal, or group name that created the pipeline |  |
| `run_as` | string | The email of the user, ID of the service principal, or group name whose permissions are used for the pipeline run |  |
| `tags` | map | The user-supplied custom tags associated with this job |  |
| `settings` | struct | The settings of the pipeline | See [Pipeline settings](#pipeline-settings) |
| `configuration` | map | The user-supplied configuration of the pipeline |  |
| `change_time` | timestamp | The time when the pipeline was last modified | Timezone recorded as +00:00 (UTC) |
| `delete_time` | timestamp | The time when the pipeline was deleted by the user | Timezone recorded as +00:00 (UTC) |
| `create_time` | timestamp | The time when a pipeline was created by the user. Timezone recorded as +00:00 (UTC). | Not populated for rows emitted before early December 2025 |

#### Example query

```sql
-- Get the most recent version of a pipeline
SELECT
  *,
  ROW_NUMBER() OVER(PARTITION BY workspace_id, pipeline_id ORDER BY change_time DESC) as rn
FROM
  system.lakeflow.pipelines QUALIFY rn=1

-- Enrich billing logs with pipeline metadata
with latest_pipelines AS (
  SELECT
    *,
    ROW_NUMBER() OVER(PARTITION BY workspace_id, pipeline_id ORDER BY change_time DESC) as rn
  FROM
    system.lakeflow.pipelines QUALIFY rn=1
)
SELECT
  usage.*,
  pipelines.*
FROM system.billing.usage
LEFT JOIN latest_pipelines
  ON (usage.workspace_id = pipelines.workspace_id
    AND usage.usage_metadata.dlt_pipeline_id = pipelines.pipeline_id)
WHERE
  usage.usage_metadata.dlt_pipeline_id IS NOT NULL
```
