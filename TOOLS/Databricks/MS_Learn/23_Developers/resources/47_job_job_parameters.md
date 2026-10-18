---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/47_job_job_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.parameters

[← job - job.notification\_settings](<46_job_job_notification_settings.md>) · [job - job.queue →](<48_job_job_queue.md>) · section 47/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 47/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

A list of job parameter definitions.

Each item in the list is a `JobParameter`:

| Key | Type | Description |
| --- | --- | --- |
| `default` | String | Required. Default value of the parameter, for example, "users". |
| `name` | String | Required. The name of the defined parameter, for example, "table". Valid values only contain alphanumeric characters, `_`, `-`, and `.`. |
