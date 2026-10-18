---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/49_job_job_schedule"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.schedule

[← job - job.queue](<48_job_job_queue.md>) · [job - job.trigger →](<50_job_job_trigger.md>) · section 49/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 49/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Schedule configuration for periodic job execution.

| Key | Type | Description |
| --- | --- | --- |
| `quartz_cron_expression` | String | A Cron expression using Quartz syntax that specifies when the job runs. For example, `0 0 9 * * ?` runs the job every day at 9:00 AM UTC. |
| `timezone_id` | String | The timezone for the schedule. For example, `America/Los_Angeles` or `UTC`. |
| `pause_status` | String | Whether the schedule is paused or not. Valid values: `PAUSED`, `UNPAUSED`. |
