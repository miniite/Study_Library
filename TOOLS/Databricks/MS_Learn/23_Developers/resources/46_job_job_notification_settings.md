---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/46_job_job_notification_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.notification\_settings

[← job - job.job\_clusters](<45_job_job_job_clusters.md>) · [job - job.parameters →](<47_job_job_parameters.md>) · section 46/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 46/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Notification settings that apply to all notifications for the job.

| Key | Type | Description |
| --- | --- | --- |
| `no_alert_for_skipped_runs` | Boolean | Whether to skip sending alerts for skipped runs. |
| `no_alert_for_canceled_runs` | Boolean | Whether to skip sending alerts for canceled runs. |
