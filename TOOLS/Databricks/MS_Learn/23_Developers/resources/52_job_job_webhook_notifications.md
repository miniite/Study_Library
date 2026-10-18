---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/52_job_job_webhook_notifications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.webhook\_notifications

[← job - job.triggers](<51_job_job_triggers.md>) · [job\_run →](<53_job_run.md>) · section 52/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 52/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Webhook notification settings for job runs.

| Key | Type | Description |
| --- | --- | --- |
| `on_start` | Sequence | A list of webhook notification IDs to notify when a run starts. |
| `on_success` | Sequence | A list of webhook notification IDs to notify when a run succeeds. |
| `on_failure` | Sequence | A list of webhook notification IDs to notify when a run fails. |
| `on_duration_warning_threshold_exceeded` | Sequence | A list of webhook notification IDs to notify when a run duration exceeds the warning threshold. |
| `on_streaming_backlog_exceeded` | Sequence | A list of system notification IDs to call when any streaming backlog thresholds are exceeded for any stream. Streaming backlog thresholds can be set in the `health` field using the following metrics: `STREAMING_BACKLOG_BYTES`, `STREAMING_BACKLOG_RECORDS`, `STREAMING_BACKLOG_SECONDS`, or `STREAMING_BACKLOG_FILES`. Alerting is based on the 10-minute average of these metrics. If the issue persists, notifications are resent every 30 minutes. A maximum of 3 destinations can be specified. |
| `on_maintenance_start` | Sequence | An optional list of system notification IDs to call when platform-initiated maintenance starts for a continuous job. A maximum of 3 destinations can be specified for the `on_maintenance_start` property. *Added in Databricks CLI version 1.20.0* |
| `on_maintenance_complete` | Sequence | An optional list of system notification IDs to call when platform-initiated maintenance completes for a continuous job. A maximum of 3 destinations can be specified for the `on_maintenance_complete` property. *Added in Databricks CLI version 1.20.0* |

#### Examples

The following example defines a job with the resource key `hello-job` with one notebook task:

```yaml
resources:
  jobs:
    hello-job:
      name: hello-job
      tasks:
        - task_key: hello-task
          notebook_task:
            notebook_path: ./hello.py
```

The following example defines a job with a SQL notebook:

```yaml
resources:
  jobs:
    job_with_sql_notebook:
      name: 'Job to demonstrate using a SQL notebook with a SQL warehouse'
      tasks:
        - task_key: notebook
          notebook_task:
            notebook_path: ./select.sql
            warehouse_id: 799f096837fzzzz4
```

For additional job configuration examples, see [Job configuration](<../examples_aa3d9c/_index.md>).

For information about defining job tasks and overriding job settings, see:

- [Add tasks to jobs in Declarative Automation Bundles](<../job_task_types.md>)
- [Job task settings override](<../overrides/_index.md>)
