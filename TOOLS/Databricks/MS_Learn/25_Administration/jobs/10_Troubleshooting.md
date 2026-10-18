---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs/10_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference - Troubleshooting

[← Common join patterns](<09_Common_join_patterns.md>) · [Reference values →](<11_Reference_values.md>) · section 10/11 of [Jobs system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Job is not logged in the `lakeflow.jobs` table

If a job is not visible in the system tables:

- The job was created in a different region
- Recent job creation (table lag)
- While the latest record for each `job_id` is always retained, older historical records beyond the 365-day retention window are removed. If you need a fresh record, modify any of the job's fields present in the schema to emit a new row. Saving the job without changing its settings doesn't emit a new row.

### Can't find a job seen in the `job_run_timeline` table

Not all job runs are visible everywhere. While `JOB_RUN` entries appear in all job-related tables, `WORKFLOW_RUN` (notebook workflow runs) are recorded only in `job_run_timeline` and `SUBMIT_RUN` (one-time submitted runs) are only recorded in both timeline tables. These runs are not populated to other job system tables like `jobs` or `job_tasks`.

See the [Run types](#run-type) table below for a detailed breakdown of where each type of run is visible and accessible.

### Job run not visible in `billing.usage` table

In `system.billing.usage`, the `usage_metadata.job_id` is only populated for jobs that run on job compute or serverless compute.

Additionally, `WORKFLOW_RUN` jobs do not have their own `usage_metadata.job_id` or `usage_metadata.job_run_id` attribution in `system.billing.usage`.
Instead, their compute usage is attributed to the parent notebook that triggered them.
This means when a notebook launches a workflow run, all compute costs appear under the parent notebook's usage, not as a separate workflow job.

See [Usage metadata reference](<../billing/_index.md>) for more information.

### Calculate the cost of a job running on an all-purpose compute

Precise cost calculation for jobs running on purpose compute is not possible with 100% accuracy. When a job runs on an interactive (all-purpose) compute, multiple workloads like notebooks, SQL queries, or other jobs often run simultaneously on that same compute resource. Because the cluster resources are shared, there's no direct 1:1 mapping between computing costs and individual job runs.

For accurate job cost tracking, Databricks recommends running jobs on dedicated job compute or serverless compute, where the `usage_metadata.job_id` and `usage_metadata.job_run_id` allow for precise cost attribution.

If you must use all-purpose compute, you can:

- Monitor overall cluster usage and costs in `system.billing.usage` based on `usage_metadata.cluster_id`.
- Track job runtime metrics separately.
- Consider that any cost estimate will be approximate due to shared resources.

See [Usage metadata reference](<../billing/_index.md>) for more information on cost attribution.
