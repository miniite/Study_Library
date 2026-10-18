---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection

**Learn page, split into 10 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page describes what anomaly detection is, what it monitors, and how to use it.

Important

Anomaly detection uses [default storage](<../../25_Administration/default_storage.md>) to store scan results in the `system.data_quality_monitoring.table_results` system table. You are not billed for this storage.

## Sections (read in order)

1. [What is anomaly detection?](<01_What_is_anomaly_detection.md>)
2. [How does anomaly detection work?](<02_How_does_anomaly_detection_work.md>)
3. [Enable anomaly detection](<03_Enable_anomaly_detection.md>)
4. [Health indicators](<04_Health_indicators.md>)
5. [View data quality monitoring results in the UI](<05_View_data_quality_monitoring_resul.md>)
6. [Root cause analysis](<06_Root_cause_analysis.md>)
7. [View recently resolved incidents](<07_View_recently_resolved_incidents.md>)
8. [View metastore-level results](<08_View_metastore_level_results.md>)
9. [Table quality details](<09_Table_quality_details.md>)
10. [Legacy anomaly detection](<10_Legacy_anomaly_detection.md>)
