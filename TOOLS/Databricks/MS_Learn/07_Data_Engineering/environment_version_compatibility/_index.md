---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_version_compatibility"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Environment version compatibility

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility)

<!-- explainer:start -->
> **From Microsoft Learn** - Limitations, behavior changes, compatibility scan, and event reference for environment versions on Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Environment versions for Lakeflow pipelines are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Pipelines with an [environment version](<../environment_versions.md>) set run Python code through [Spark Connect](https://spark.apache.org/docs/latest/spark-connect-overview.html). The following sections cover what is incompatible, what behaves differently, and how Databricks scans a pipeline for affected patterns.

## Sections (read in order)

1. [Limitations + Behavior changes](<01_Limitations_Behavior_changes.md>)
2. [Compatibility scan](<02_Compatibility_scan.md>)
3. [Compatibility events reference](<03_Compatibility_events_reference.md>)
4. [Find compatibility events in the event log](<04_Find_compatibility_events_in_the_e.md>)
