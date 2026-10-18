---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/materialization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dataset materialization in AI/BI dashboards

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization)

<!-- explainer:start -->
> **From Microsoft Learn** - Enable dataset materialization for AI/BI dashboards to pre-compute and store dataset results, so dashboards render faster with fewer warehouse queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization](https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **AI/BI Dashboard Materialization** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

AI/BI dashboards are built on dashboard-scoped datasets. By default, every dataset is evaluated live, so each time a dashboard loads or a viewer interacts with it, the underlying queries, joins, and source scans run again on your SQL warehouse. For dashboards built on expensive source queries or many joins, rerunning those queries on every interaction is slow and costly.

Dataset materialization pre-computes and stores the results behind a dataset, so the heavy work happens one time on a schedule instead of on every dashboard load or interaction. Interactions then render from the stored results, which makes published dashboards faster.

Materialization uses Unity Catalog metric view materialization technology. See [Materialization for metric views](<../../27_Unity_Catalog/materialization/_index.md>).

## Sections (read in order)

1. [What gets materialized](<01_What_gets_materialized.md>)
2. [When to use materialization](<02_When_to_use_materialization.md>)
3. [Enable dataset materialization](<03_Enable_dataset_materialization.md>)
4. [Limitations](<04_Limitations.md>)
5. [Frequently asked questions](<05_Frequently_asked_questions.md>)
