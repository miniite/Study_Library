---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/monitor_output"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data profiling metric tables

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the metric tables and dashboard created by data profiling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the metric tables created by data profiling. For information about the dashboard created by a profile, see [Data profiling dashboard](<../monitor_dashboard.md>).

When a profile runs on a Databricks table, it creates or updates two metric tables: a profile metrics table and a drift metrics table.

- The profile metrics table contains summary statistics for each column and for each combination of time window, slice, and grouping columns. For `InferenceLog` analysis, the analysis table also contains model accuracy metrics.
- The drift metrics table contains statistics that track changes in distribution for a metric. Drift tables can be used to visualize or alert on changes in the data instead of specific values. The following types of drift are computed:
  - Consecutive drift compares a window to the previous time window. Consecutive drift is only calculated if a consecutive time window exists after aggregation according to the specified granularities.
  - Baseline drift compares a window to the baseline distribution determined by the baseline table. Baseline drift is only calculated if a baseline table is provided.

## Sections (read in order)

1. [Where metric tables are located + How profile statistics are computed](<01_Where_metric_tables_are_located_Ho.md>)
2. [Column schemas for generated tables](<02_Column_schemas_for_generated_table.md>)
