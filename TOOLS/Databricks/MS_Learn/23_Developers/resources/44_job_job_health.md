---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/44_job_job_health"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.health

[← job - job.git\_source](<43_job_job_git_source.md>) · [job - job.job\_clusters →](<45_job_job_job_clusters.md>) · section 44/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 44/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Health monitoring configuration for the job.

| Key | Type | Description |
| --- | --- | --- |
| `rules` | Sequence | A list of job health rules. Each rule contains a `metric` and `op` (operator) and `value`. See [job.health.rules](#job-health-rules). |

#### job.health.rules

**`Type: Sequence`**

A list of job health rules.

Each item in the list is a `JobHealthRule`:

| Key | Type | Description |
| --- | --- | --- |
| `metric` | String | Specifies the health metric that is being evaluated for a particular health rule.   - `RUN_DURATION_SECONDS`: Expected total time for a run in seconds. - `STREAMING_BACKLOG_BYTES`: An estimate of the maximum bytes of data waiting to be consumed across all streams. - `STREAMING_BACKLOG_RECORDS`: An estimate of the maximum offset lag across all streams. - `STREAMING_BACKLOG_SECONDS`: An estimate of the maximum consumer delay across all streams. - `STREAMING_BACKLOG_FILES`: An estimate of the maximum number of outstanding files across all streams. |
| `op` | String | Specifies the operator used to compare the health metric value with the specified threshold. |
| `value` | Integer | Specifies the threshold value that the health metric should obey to satisfy the health rule. |
