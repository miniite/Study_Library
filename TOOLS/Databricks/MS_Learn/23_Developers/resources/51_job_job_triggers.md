---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/51_job_job_triggers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.triggers

[← job - job.trigger](<50_job_job_trigger.md>) · [job - job.webhook\_notifications →](<52_job_job_webhook_notifications.md>) · section 51/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 51/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

A list of triggers attached to this job. A run starts when any active trigger evaluates to true. Exactly one trigger type must be set on each item. Cannot be set in the same request as the legacy `schedule`, `trigger`, or `continuous` fields.

*Added in Databricks CLI version 1.13.0*

Each item in the list is a trigger:

| Key | Type | Description |
| --- | --- | --- |
| `continuous` | Map | (Beta) Continuous trigger configuration. *Added in Databricks CLI version 1.13.0* |
| `file_arrival` | Map | (Beta) File arrival trigger configuration. *Added in Databricks CLI version 1.13.0* |
| `pause_status` | String | (Beta) Whether this trigger is paused. Defaults to `UNPAUSED` when unset. Valid values are `UNPAUSED` and `PAUSED`. *Added in Databricks CLI version 1.13.0* |
| `periodic` | Map | (Beta) Periodic trigger configuration. *Added in Databricks CLI version 1.13.0* |
| `schedule` | Map | (Beta) Cron schedule trigger configuration. *Added in Databricks CLI version 1.13.0* |
| `table_update` | Map | (Beta) Table update trigger configuration. *Added in Databricks CLI version 1.13.0* |
