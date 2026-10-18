---
id: "TOOLS/Databricks/MS_Learn/25_Administration/pipeline_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline events system table reference

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the pipeline events system table for Lakeflow pipelines. Documents the schema, severity levels, common event types, and example queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This article is a reference for the `pipeline_events` system table, which records [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) event log entries for pipelines in your account. Each row is an immutable event from the pipeline event log, capturing lifecycle transitions, flow progress, data quality metrics, errors, cluster resources, and other operational data across all pipelines and workspaces within a region.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Detailed schema reference](<02_Detailed_schema_reference.md>)
3. [Example queries](<03_Example_queries.md>)
4. [Common join patterns](<04_Common_join_patterns.md>)
5. [Setting up alerts](<05_Setting_up_alerts.md>)
6. [Reference values](<06_Reference_values.md>)
