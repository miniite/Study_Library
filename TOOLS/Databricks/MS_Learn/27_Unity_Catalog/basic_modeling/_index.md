---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/basic_modeling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model metric views

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling)

<!-- explainer:start -->
> **From Microsoft Learn** - Define the core components of a Unity Catalog metric view: sources, fields, measures, filters, and joins, so every user reports the same value for each KPI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric views create a semantic layer for your data, transforming tables and views into standardized business metrics. They define what to measure, how to aggregate it, and how to segment it. As a result, every user across the organization reports the same value for the same KPI, which eliminates inconsistent reporting and enables flexible analysis across any fields.

The core components you define are sources, joins, filters, fields, and measures.

For a full example with joins, fields, measures, and agent metadata, see [Tutorial: build a metric view with joins and data modeling](<../tpch_example/_index.md>).

## Sections (read in order)

1. [Core components](<01_Core_components.md>)
2. [Define a source](<02_Define_a_source.md>)
3. [Fields](<03_Fields.md>)
4. [Measures](<04_Measures.md>)
5. [Work with joins](<05_Work_with_joins.md>)
6. [Best practices](<06_Best_practices.md>)
