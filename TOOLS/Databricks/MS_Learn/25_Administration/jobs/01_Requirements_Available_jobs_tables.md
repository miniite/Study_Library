---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/01_Requirements_Available_jobs_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Requirements + Available jobs tables

[← overview](<_index.md>) · [Detailed schema reference - Query an SCD2 table →](<02_Detailed_schema_reference_Query_an.md>) · section 1/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- To access these system tables, users must either:
  - Be both a metastore admin and an account admin, or
  - Have `USE` and `SELECT` permissions on the system schemas. See [Grant access to system tables](<../system_tables/_index.md>).

All job-related system tables live in the `system.lakeflow` schema. Currently, the schema hosts six tables:

| Table | Description | Supports streaming | Free retention period | Includes global or regional data |
| --- | --- | --- | --- | --- |
| [jobs](#jobs) | Tracks all jobs created in the account | Yes | 365 days | Regional |
| [job\_tasks](#job-tasks) | Tracks all job tasks that run in the account | Yes | 365 days | Regional |
| [job\_run\_timeline](#runs) | Tracks the job runs and related metadata | Yes | 365 days | Regional |
| [job\_task\_run\_timeline](#task-timeline) | Tracks job task runs and related metadata | Yes | 365 days | Regional |
| [pipelines](#pipelines) | Tracks all pipelines created in the account | Yes | 365 days | Regional |
| [pipeline\_update\_timeline](#pipeline-update-timeline) | Tracks the pipeline updates and related metadata | Yes | 365 days | Regional |

Note

In addition to the 365-day retention window, Databricks retains the most recent record for each entity in the slowly changing dimension (SCD2) tables (`jobs`, `job_tasks`, and `pipelines`). This means the latest historical entry for each `job_id`, `job_task`, or `pipeline_id` is always available, even if it is older than 365 days. Records beyond the 365-day window other than the latest entry per entity are removed.

## Record availability

For the `jobs`, `job_tasks`, `job_run_timeline`, and `job_task_run_timeline` tables, records are typically available within one hour. Data delivery for new workspaces can take longer than this.

Note

For the `job_run_timeline` and `job_task_run_timeline` tables, availability is measured from the `period_end_time` column. See [timeline slicing logic](#run-timeline-slicing-logic).
