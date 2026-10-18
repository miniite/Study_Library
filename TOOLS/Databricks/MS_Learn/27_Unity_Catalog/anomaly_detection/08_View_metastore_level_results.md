---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/08_View_metastore_level_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - View metastore-level results

[← View recently resolved incidents](<07_View_recently_resolved_incidents.md>) · [Table quality details →](<09_Table_quality_details.md>) · section 8/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view data quality results across your entire metastore, use one of the following:

- [Data Quality Monitoring dashboard](#dqm-dashboard): A built-in dashboard that summarizes table health across all catalogs in the metastore.
- [Dashboard template](#dqm-template): A template that you import to build a dashboard from the results table.

### Data Quality Monitoring dashboard

The **Data Quality Monitoring** dashboard summarizes table health across your metastore. To open it, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the workspace sidebar, then select ![Shield icon.](<../../_media/shieldicon_c07121_a04be1.svg>) **Govern** > **Data Quality Monitoring**.

Any user can view the dashboard. Results are scoped to the catalogs and tables that the user has permission to access.

By default, the dashboard shows results for **All Catalogs** and includes:

- **Data Quality**: The percentage of healthy tables across the metastore, along with the total number of healthy and unhealthy tables.
- **All monitored catalogs**: A list of monitored catalogs, sorted with the most unhealthy catalogs first. For each catalog, the list shows the number of tables monitored, the number of unhealthy critical tables, the percentage of healthy tables, and the catalog owner.

To scope the results to a single catalog, select it from the **Catalog** drop-down menu.

![Metastore-level Data Quality Monitoring dashboard.](<../../_media/dqm_metastore_level_dashboard_09136e_c54f9c.png>)

### Import a dashboard template

You can also import a template to your workspace. This template creates a dashboard that lets you view all quality results across the metastore.

To use this template, you must have access to the `system.data_quality_monitoring.table_results` table. By default, only account admins have access to this table. They can grant access to others as needed.

To import and use the template:

1. Download the template file: [metastore-quality-dashboard.lvdash.json](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/metastore-quality-dashboard.lvdash.json).
2. In the workspace sidebar, click ![Dashboards Icon](<../../_media/dashboards_icon_fd6c9c_22cb8b.png>) **Dashboards**.
3. In the upper-right corner, select **Import dashboard from file** from the **Create dashboard** drop-down menu.
4. In the dialog, click **Choose file**, navigate to the template file, and click **Import dashboard**.

The file is imported and the dashboard appears.

![Example of metastore-level data quality dashboard.](<../../_media/metastore_data_quality_dashboard_781bf3_1a1e06.png>)
