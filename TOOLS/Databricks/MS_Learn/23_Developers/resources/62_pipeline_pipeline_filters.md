---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/62_pipeline_pipeline_filters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - pipeline - pipeline.filters

[← pipeline - pipeline.event\_log](<61_pipeline_pipeline_event_log.md>) · [pipeline - pipeline.ingestion\_definition →](<63_pipeline_pipeline_ingestion_defini.md>) · section 62/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 62/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Filters that determine which pipeline packages to include in the deployed graph.

| Key | Type | Description |
| --- | --- | --- |
| `include` | Sequence | A list of package names to include. |
| `exclude` | Sequence | A list of package names to exclude. |
