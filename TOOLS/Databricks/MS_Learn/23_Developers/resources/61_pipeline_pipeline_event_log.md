---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/61_pipeline_pipeline_event_log"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - pipeline - pipeline.event\_log

[← pipeline - pipeline.environment](<60_pipeline_pipeline_environment.md>) · [pipeline - pipeline.filters →](<62_pipeline_pipeline_filters.md>) · section 61/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 61/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Event log configuration for the pipeline.

| Key | Type | Description |
| --- | --- | --- |
| `catalog` | String | The Unity Catalog catalog the event log is published under. |
| `name` | String | The name the event log is published to in Unity Catalog. |
| `schema` | String | The Unity Catalog schema the event log is published under. |
