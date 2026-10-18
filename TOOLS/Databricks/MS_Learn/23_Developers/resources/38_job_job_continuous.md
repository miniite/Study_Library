---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/38_job_job_continuous"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.continuous

[← job](<37_job.md>) · [job - job.deployment →](<39_job_job_deployment.md>) · section 38/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 38/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Configuration for continuous job execution.

| Key | Type | Description |
| --- | --- | --- |
| `maintenance_window` | Map | Defines when platform-initiated maintenance may run for this job. If unspecified, maintenance may run at any time. *Added in Databricks CLI version 1.16.0* |
| `pause_status` | String | Whether the continuous job is paused or not. Valid values: `PAUSED`, `UNPAUSED`. |
| `task_retry_mode` | String | Indicate how the continuous job is applying task level retries. Valid values are `NEVER` and `ON_FAILURE`. Defaults to `NEVER`. |
