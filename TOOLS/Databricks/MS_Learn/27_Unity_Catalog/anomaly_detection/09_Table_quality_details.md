---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/09_Table_quality_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - Table quality details

[← View metastore-level results](<08_View_metastore_level_results.md>) · [Legacy anomaly detection →](<10_Legacy_anomaly_detection.md>) · section 9/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Table Quality Details** UI allows you to dive deeper into trends and understand why anomalies were detected for specific tables in your schema. You can access this view in several ways:

- From the **Results UI** (new experience), by clicking on the review link in the incidents list.
- From the **Monitoring Dashboard** (legacy Lakeview dashboard), by clicking on the table name in the Quality Overview tab.
- From the **UC Table viewer**, by visiting the **Quality** tab on the table page.

All options take you to the same **Table Quality Details** view for the selected table. You need the `SELECT` privilege on the table to open this view.

Given a table, the UI shows summaries from each quality check for the table, with graphs of predicted and observed values at each evaluation timestamp. The graphs plot results from the last 1 week of data.

![Table Quality Details UI for anomaly detection.](<../../_media/anomaly_detection_table_quality_details_772375.png>)

If the table failed the quality checks, the UI also displays any upstream jobs that were identified as the root cause.

![Table Quality Details UI root cause table.](<../../_media/anomaly_detection_table_quality_root_cau_231327.png>)

## Set up alerts

To set up alerts that notify you when anomaly detection identifies a data quality issue, see [Alerts for anomaly detection](<../alerts.md>).

## Limitations

- Anomaly detection does not support views or foreign tables.
- The determination of completeness does not take into account metrics such as the fraction of nulls, zero values, or NaN.
