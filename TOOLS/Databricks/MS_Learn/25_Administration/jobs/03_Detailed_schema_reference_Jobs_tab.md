---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/03_Detailed_schema_reference_Jobs_tab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Detailed schema reference - Jobs table schema

[← Detailed schema reference - Query an SCD2 table](<02_Detailed_schema_reference_Query_an.md>) · [Detailed schema reference - Job task table schema →](<04_Detailed_schema_reference_Job_task.md>) · section 3/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `jobs` table is a slowly changing dimension table (SCD2). When a row changes, a new row is emitted with the updated values, so the table contains the full history of each job. See [Query an SCD2 table](#scd2).

**Table path**: `system.lakeflow.jobs`

| Column name | Data type | Description | Notes |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this job belongs to |  |
| `workspace_id` | string | The ID of the workspace this job belongs to |  |
| `job_id` | string | The ID of the job | Only unique within a single workspace |
| `name` | string | The user-supplied name of the job |  |
| `description` | string | The user-supplied description of the job | This field is empty if you have [customer-managed keys](https://docs.databricks.com/en/security/keys/customer-managed-keys.html) configured. |
| `creator_id` | string | The ID of the principal who created the job |  |
| `tags` | map | The user-supplied custom tags associated with this job |  |
| `change_time` | timestamp | The time when the job was last modified | Timezone recorded as +00:00 (UTC). Saving a job without changing its settings doesn't emit a new row, so this value stays at the last change. |
| `delete_time` | timestamp | The time when the job was deleted by the user | Timezone recorded as +00:00 (UTC) |
| `run_as` | string | The ID of the user or service principal whose permissions are used for the job run |  |
| `trigger` | struct | The trigger configuration for the job | `NULL` when a job has more than one trigger. See `triggers` for the complete set. Not populated for rows emitted before early December 2025. |
| `trigger_type` | string | The type of trigger for the job | `MULTIPLE` indicates the job has more than one trigger. Not populated for rows emitted before early December 2025. |
| `triggers` | array | The full set of all trigger configurations for the job, each with the same structure as `trigger`. | Populated for all jobs with triggers. When a job has multiple triggers, this column includes the only complete view of all trigger configurations. |
| `run_as_user_name` | string | The email of the user, the ID of the service principal, or group name whose permissions are used for the job run | Not populated for rows emitted before early December 2025 |
| `creator_user_name` | string | The email of the user, the ID of the service principal, or group name who created the job | Not populated for rows emitted before early December 2025 |
| `paused` | boolean | Indicates whether the job is paused | Not populated for rows emitted before early December 2025 |
| `timeout_seconds` | long | The timeout duration for the job in seconds | Not populated for rows emitted before early December 2025 |
| `health_rules` | array | Set of health rules defined for this job | Not populated for rows emitted before early December 2025 |
| `deployment` | struct | Deployment information for jobs managed by external sources | Not populated for rows emitted before early December 2025 |
| `create_time` | timestamp | The time at which this job was created. Timezone recorded as +00:00 (UTC). | Not populated for rows emitted before early December 2025 |

#### Example query

```sql
-- Get the most recent version of a job
SELECT
  *,
  ROW_NUMBER() OVER(PARTITION BY workspace_id, job_id ORDER BY change_time DESC) as rn
FROM
  system.lakeflow.jobs QUALIFY rn=1
```

To return one row per trigger, including jobs with multiple triggers, expand the `triggers` array:

```sql
SELECT
  workspace_id,
  job_id,
  trigger.*
FROM (
  SELECT
    *,
    ROW_NUMBER() OVER(PARTITION BY workspace_id, job_id ORDER BY change_time DESC) as rn
  FROM system.lakeflow.jobs QUALIFY rn=1
)
LATERAL VIEW EXPLODE(triggers) AS trigger
```
