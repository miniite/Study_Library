---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_relationships"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard relationships

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/)

<!-- explainer:start -->
> **From Microsoft Learn** - Dashboard relationships build multi-fact semantic models scoped to an AI/BI dashboard by defining how datasets join, without pre-joining data in SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Dashboard relationships let you model the join logic between your datasets in AI/BI dashboards, so you can build multi-fact, multi-grain data models and reusable cross-dataset measures without pre-joining data in SQL. You model the relationship once, then use it across every visualization in the dashboard.

## Sections (read in order)

1. [What problem do relationships solve? + How do dashboard relationships work?](<01_What_problem_do_relationships_solv.md>)
2. [What data models are supported?](<02_What_data_models_are_supported.md>)
3. [How do cross-dataset measures work?](<03_How_do_cross_dataset_measures_work.md>)
4. [How do dashboard relationships compare to metric views?](<04_How_do_dashboard_relationships_com.md>)
