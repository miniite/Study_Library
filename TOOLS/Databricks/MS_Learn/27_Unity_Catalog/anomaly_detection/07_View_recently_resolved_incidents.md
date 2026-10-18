---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/07_View_recently_resolved_incidents"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - View recently resolved incidents

[← Root cause analysis](<06_Root_cause_analysis.md>) · [View metastore-level results →](<08_View_metastore_level_results.md>) · section 7/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The **Recently Resolved Incidents** section of the data quality monitoring dashboard shows tables that were previously unhealthy but have since recovered on their own. A table appears in this section when its status changes from **Unhealthy** to **Healthy** automatically, without manual intervention.

![Recently Resolved Incidents section showing tables that returned to a Healthy status within the last seven days.](<../../_media/anomaly_detection_dqm_recently_resolved_5ea160.png>)

Monitoring recently auto-resolved incidents helps you identify self-healing data quality issues. Typically, these issues are transient problems such as upstream delays or staleness windows that resolve after fresh data arrives. Reviewing auto-resolved incidents helps you distinguish flaky issues from persistent problems and ensures that your tables remain healthy over time.

The following table describes the columns in this section:

| Column | Description |
| --- | --- |
| Schema | The schema containing the table. |
| Table | The name of the table. |
| Status | The current status of the table. Tables in this section always show **Healthy**. |
| Resolution | How the incident was resolved. Shows **Auto-resolved** if the table recovered on its own, or **Not an issue** if a user dismissed the incident using the [Not an issue](#manage-incidents) action. |
| Resolved | Time when the table's status last changed to **Healthy**. |
| Impact | A qualitative measure of downstream impact (**High**, **Medium**, or **Low**), based on the number of downstream tables and queries affected. |
| Results | A link to the [table quality page](#table-quality) where you can view historical trends and visualizations for the table. |
