---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/04_Health_indicators"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - Health indicators

[← Enable anomaly detection](<03_Enable_anomaly_detection.md>) · [View data quality monitoring results in the UI →](<05_View_data_quality_monitoring_resul.md>) · section 4/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you enable anomaly detection on a schema, health indicators appear on the schema and table overview pages in Catalog Explorer. The health indicator shows a summary of table health for data consumers and business users without requiring them to navigate to the [Data Quality Monitoring UI](#incidents). Users need the `SELECT` privilege on the table or the `BROWSE` privilege on the parent catalog to view the health indicator. To view the [table quality details](#table-quality) behind the status, users need the `SELECT` privilege on the table.

![Health indicators for tables in a schema.](<../../_media/anomaly_detection_health_indicators_20f4_30f1dd.png>)

The following table describes each health indicator status:

| Status | Description |
| --- | --- |
| Healthy | All anomaly detection checks passed in the most recent scan. |
| Unhealthy | One or more checks detected an anomaly, such as a freshness or completeness issue. |
| Training | Anomaly detection is building a baseline model from historical data. Newly monitored tables display this status until the model has enough data to evaluate quality. |
| Error | Anomaly detection encountered an error while monitoring this table. |
| Excluded | The table is explicitly excluded from anomaly detection. |
| Not enabled | Anomaly detection is not enabled on the schema containing this table. |

Note

Smart scanning might delay the population of health indicators for some tables by up to two weeks if the table was skipped during the initial scan. The health indicator is populated on the next scheduled rescan.

Health indicators also appear on table nodes in the [lineage graph](<../data_lineage/_index.md>), so you can review the health status of upstream and downstream tables as you explore lineage.

![Health indicators on table nodes in the lineage graph.](<../../_media/anomaly_detection_lineage_health_indicat_7e1541.png>)
