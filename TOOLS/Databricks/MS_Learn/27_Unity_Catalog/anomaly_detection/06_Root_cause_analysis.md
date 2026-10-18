---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/06_Root_cause_analysis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - Root cause analysis

[← View data quality monitoring results in the UI](<05_View_data_quality_monitoring_resul.md>) · [View recently resolved incidents →](<07_View_recently_resolved_incidents.md>) · section 6/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For each unhealthy table, anomaly detection identifies the most likely source of the quality problem. It analyzes the relationships between monitored assets to determine whether the problem originates in the table itself or in an upstream dependency. This analysis uses Unity Catalog [data lineage](<../data_lineage/_index.md>) to reason about multi-level relationships between assets.

When anomaly detection identifies a likely source, that source appears in the **Root Cause** column of the **Unhealthy** tab in the [Data Quality Monitoring UI](#incidents). The column shows the most likely reason for the issue, such as a job failure or upstream table health issue.

![The Root Cause column in the Unhealthy tab, showing the most likely reason for the issue.](<../../_media/dqm_root_cause_analysis_03133f_33f328.png>)

Root cause information is also available in alerts for anomaly detection. See [Alerts for anomaly detection](<../alerts.md>).
