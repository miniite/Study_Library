---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/40_job_job_email_notifications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.email\_notifications

[← job - job.deployment](<39_job_job_deployment.md>) · [job - job.environment\_variables →](<41_job_job_environment_variables.md>) · section 40/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 40/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Email notification settings for job runs.

| Key | Type | Description |
| --- | --- | --- |
| `on_start` | Sequence | A list of email addresses to notify when a run starts. |
| `on_success` | Sequence | A list of email addresses to notify when a run succeeds. |
| `on_failure` | Sequence | A list of email addresses to notify when a run fails. |
| `on_duration_warning_threshold_exceeded` | Sequence | A list of email addresses to notify when a run duration exceeds the warning threshold. |
| `no_alert_for_skipped_runs` | Boolean | Whether to skip sending alerts for skipped runs. |
| `on_streaming_backlog_exceeded` | Sequence | A list of email addresses to notify when any streaming backlog thresholds are exceeded for any stream. Streaming backlog thresholds can be set in the `health` field using the following metrics: `STREAMING_BACKLOG_BYTES`, `STREAMING_BACKLOG_RECORDS`, `STREAMING_BACKLOG_SECONDS`, or `STREAMING_BACKLOG_FILES`. Alerting is based on the 10-minute average of these metrics. If the issue persists, notifications are resent every 30 minutes. |
| `on_maintenance_start` | Sequence | A list of email addresses to notify when platform-initiated maintenance starts for a continuous job. *Added in Databricks CLI version 1.20.0* |
| `on_maintenance_complete` | Sequence | A list of email addresses to notify when platform-initiated maintenance completes for a continuous job. *Added in Databricks CLI version 1.20.0* |
