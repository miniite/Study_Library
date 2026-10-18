---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification/03_Classify_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Classification - Classify views

[← Use data classification](<02_Use_data_classification.md>) · [View classification results →](<04_View_classification_results.md>) · section 3/6 of [Data Classification](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to automatically classify and tag sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Data Classification View Scanning** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

By default, Data Classification scans tables, streaming tables, and materialized views. When view scanning is enabled, Data Classification also scans the columns of regular Unity Catalog views and classifies sensitive data in them, using the same detectors and classes it applies to tables.

View classification results appear alongside your table results, both in the Data Classification results page and in the [The results system table](#results-system-table).

### Enable view scanning

After a workspace admin turns on the preview, all catalogs with Data Classification enabled in the workspace include views on their next scheduled scan.

Note

Enabling view scanning increases Data Classification cost, because views are scanned in addition to your tables. The size of the increase depends on how many views your catalogs contain and how large and complex they are. Databricks recommends enabling view scanning first in a workspace with smaller catalogs to observe the cost impact before enabling it more broadly. See [View Data Classification expenses](#view-data-classification-expenses).

### View scanning limitations

- **Classification tags are not applied to view columns by default.** Unlike tables, views are classified but their columns are not tagged with `class.*`, because a classification tag on a view can conflict with an existing column-mask or row-filter policy and make the view non-queryable. If [ABAC on Views](<../policies/_index.md>) (Beta) is enabled, auto-tagging of view columns is supported. In either case, you get the full classification results in the results page and the [The results system table](#results-system-table).
- **Views with unsafe definitions are not scanned.** Views whose definitions use unsafe operations, such as legacy Hive metastore user-defined functions, `reflect()`, and `java_method()`, are not scanned. They are reported with the status `UNSUPPORTED_VIEW_DEFINITION`.
- **Metric views are not scanned.** [Metric views](<../metric_views.md>) are excluded from view scanning and do not appear in view classification results.
