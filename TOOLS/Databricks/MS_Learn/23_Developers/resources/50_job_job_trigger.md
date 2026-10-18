---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/50_job_job_trigger"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.trigger

[← job - job.schedule](<49_job_job_schedule.md>) · [job - job.triggers →](<51_job_job_triggers.md>) · section 50/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 50/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Trigger configuration for event-driven job execution.

| Key | Type | Description |
| --- | --- | --- |
| `file_arrival` | Map | Trigger based on file arrival. See [file\_arrival](#job-trigger-file_arrival). |
| `table` | Map | Trigger based on a table. See [table](#job-trigger-table). |
| `table_update` | Map | Trigger based on table updates. See [table\_update](#job-trigger-table_update). |
| `periodic` | Map | Periodic trigger. See [periodic](#job-trigger-periodic). |
| `pause_status` | String | Whether the trigger is paused or not. Valid values: `PAUSED`, `UNPAUSED`. |

#### job.trigger.file\_arrival

**`Type: Map`**

Trigger configuration based on file arrival.

| Key | Type | Description |
| --- | --- | --- |
| `url` | String | The file path to monitor for new files. |
| `min_time_between_triggers_seconds` | Integer | Minimum time in seconds between trigger events. |
| `wait_after_last_change_seconds` | Integer | Wait time in seconds after the last file change before triggering. |

#### job.trigger.table

**`Type: Map`**

Trigger configuration based on a table.

| Key | Type | Description |
| --- | --- | --- |
| `table_names` | Sequence | A list of table names to monitor. |
| `condition` | String | The SQL condition that must be met to trigger the job. |

#### job.trigger.table\_update

**`Type: Map`**

Trigger configuration based on table updates.

| Key | Type | Description |
| --- | --- | --- |
| `table_names` | Sequence | A list of table names to monitor for updates. |
| `condition` | String | The SQL condition that must be met to trigger the job. |
| `wait_after_last_change_seconds` | Integer | Wait time in seconds after the last table update before triggering. |

#### job.trigger.periodic

**`Type: Map`**

Periodic trigger configuration.

| Key | Type | Description |
| --- | --- | --- |
| `interval` | Integer | The interval value for the periodic trigger. |
| `unit` | String | The unit of time for the interval. Valid values: `HOURS`, `DAYS`, `WEEKS`. |
