---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/05_View_data_quality_monitoring_resul"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - View data quality monitoring results in the UI

[← Health indicators](<04_Health_indicators.md>) · [Root cause analysis →](<06_Root_cause_analysis.md>) · section 5/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

On October 7, 2025, Databricks released a new version of the Data Quality Monitoring UI. Schemas enabled for data quality monitoring on or after that date automatically use this new UI. This section describes this latest version of the UI.

For information about the legacy UI, see  [Data quality dashboard (legacy)](#dashboard).

Databricks recommends that you enable the new version for all of your existing schemas.

To enable the new version, click the **Data Quality Monitoring** toggle to turn off the feature, and then click again to turn it back on.

After you enable data quality monitoring on a schema, you can open the results page by clicking **View results**. You can also access results from all schemas that have monitoring enabled in Catalog Explorer.

The results UI contains catalog and schema dropdowns. When you select a catalog, the schema dropdown is populated with schemas in that catalog that have data quality monitoring enabled.

- If you have **MANAGE** or **SELECT** privileges on the catalog, you can view incidents at the catalog level. To view all incidents in a catalog, select **All Schemas** from the **Schema** drop-down menu.

  ![Selecting All Schemas from the Schema drop-down menu.](<../../_media/all_schemas_d4046e_64b8af.png>)
- To view incidents for a specific schema, you must also have **MANAGE**, **SELECT**, or **READ METADATA** privileges on that schema. Selecting a schema then shows incidents for just that schema.

The results page shows a summary section at the top, which displays overall data quality for the selected scope, including the percentage of healthy tables and the percentage of schemas/tables currently monitored. Below this section is a table listing incidents across all monitored tables in the selected scope. Use the buttons to display **Unhealthy**, **Healthy**, or **Error** tables.

![Incidents UI showing summary, important incidents, and all incidents tabs.](<../../_media/quality_incidents_078616_b6a370.png>)

The following table describes the columns, which are slightly different depending on if you select **Unhealthy**, **Healthy**, or **Error**.

| Column | Description |
| --- | --- |
| Status | `Healthy`, `Unhealthy`, or `Training`. |
| First Detected | When the first incident was detected. Appears only in the **Unhealthy** tab. |
| Last Scanned | When the table was last scanned. Appears only in the **Healthy** tab. |
| Reason | Whether the table is unhealthy due to freshness or completeness. Appears only in the **Unhealthy** tab. |
| Root Cause | Information about upstream jobs, pipelines, or tables contributing to the issue. Appears only in the **Unhealthy** tab. |
| Impact | A qualitative measure of downstream impact (*High*, *Medium*, or *Low*), based on the number of downstream tables and queries affected. |
| Scan Frequency | How frequently the table was scanned over the past week. |
| Results | A link to the [table quality page](#table-quality) where you can view historical trends and visualizations explaining why an anomaly was detected. |
| Error State | Error message. Appears only in the **Error** tab. |
| Details | Details about the error message. Appears only in the **Error** tab. |

## Manage unhealthy table incidents

From the **Unhealthy** tab, click **Review** in the **Results** column to open the incident details for the table. From this view, two actions are available:

- **Assign to me**: Claims ownership of the incident to indicate that it is actively being investigated. The table remains in an **Unhealthy** status. The assignment persists for 7 days.
- **Not an issue**: Marks the incident as a false positive and dismisses it. The table's status changes from **Unhealthy** to **Healthy**, and the **Resolution** column in the [Recently Resolved Incidents](#recently-resolved) section displays **Not an issue**. The dismissal persists for 7 days.

![Incident details showing the Assign to me and Not an issue actions.](<../../_media/dqm_unhealthy_table_assign_to_me_1c8c9d_8bfaa8.png>)
