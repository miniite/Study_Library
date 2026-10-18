---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/anomaly_detection/03_Enable_anomaly_detection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Anomaly detection - Enable anomaly detection

[← How does anomaly detection work?](<02_How_does_anomaly_detection_work.md>) · [Health indicators →](<04_Health_indicators.md>) · section 3/10 of [Anomaly detection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to automatically monitor freshness and completeness of your tables based on historical data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable anomaly detection on a single schema or on multiple schemas at the catalog level.

### Enable anomaly detection on a schema

To enable anomaly detection on a schema, navigate to the schema in Unity Catalog.

1. On the schema page, click the **Details** tab.
2. For **Data Quality Monitoring**, click **Enable**.

   ![Details tab for the schema page in Catalog Explorer](<../../_media/schema_details_tab_d1e9f2_7ee865.png>)
3. In the **Data Quality Monitoring** dialog, ensure that **Anomaly detection** is toggled on, then click **Save**.
4. A scan is initiated. Azure Databricks automatically scans each table at the same frequency it’s updated, providing up-to-date insights without requiring manual configuration for each table.
5. After the scan is complete, you can view anomaly detection results for your tables in the following ways:

- Health indicators appear in Catalog Explorer for each table within a schema. See [Health indicators](#health-indicators).
- On the **Details** tab of a schema with **Data Quality Monitoring** enabled, click **View results**, and then view the results in **Data Quality Monitoring**. See  [View data quality monitoring results in the UI](#incidents).
- Detected quality issues are logged in the output system table. See [Review anomaly detection logged results](<../results.md>).

### Enable anomaly detection on a catalog

You can enable anomaly detection on multiple schemas at once from the catalog. Navigate to the catalog in Unity Catalog.

1. On the catalog page, click the **Details** tab.
2. For **Data Quality Monitoring**, click **Enable**.

   ![Details tab for the catalog page in Catalog Explorer](<../../_media/catalog_details_tab_73c863_4db5a7.png>)
3. In the **Data Quality Monitoring** dialog, select the schemas that you want to monitor, then click **Save**.

   ![Data Quality Monitoring modal for enabling multiple schemas within a catalog.](<../../_media/dqm_catalog_enablement_03256d_3dad4d.png>)

   Note

   You can enable up to 50 schemas at a time. Select the top-level checkbox to enable all schemas currently available to monitor. This does not enable schemas that are added to the catalog in the future.

   You see only the schemas in the catalog on which you are the owner or have the `MANAGE` privilege.
4. Azure Databricks initiates a scan for each enabled schema, automatically scanning each table at the same frequency it’s updated, without requiring manual configuration for each table.
5. After the scan is complete, you can view anomaly detection results using any of the methods described in [Enable anomaly detection on a schema](#enable).

### Disable anomaly detection

To disable anomaly detection:

1. Click the pencil icon.

   ![Pencil icon in Advanced field of Details tab.](<../../_media/pencil_icon_5b8ae6_19daef.png>)
2. In the **Data Quality Monitoring** dialog, click the toggle.

   Important

   When you disable anomaly detection, the anomaly detection job and all anomaly detection tables and information are deleted. This action cannot be undone.

   ![Toggle switch in Data Quality Monitoring dialog.](<../../_media/data_quality_disable_toggle_20d77a_4937dc.png>)
3. Click **Save**.

To disable anomaly detection for multiple schemas at once, open the **Data Quality Monitoring** dialog from the catalog **Details** tab, clear the schemas that you no longer want to monitor, and then click **Save**.

### Additional configuration

#### Configure completeness slicing

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Configure [completeness slicing](#completeness-slicing) in the **Data Quality Monitoring** dialog for a schema:

1. Under **Monitor by slice**, click **Add slices**.

   ![Monitor by slice section of the Data Quality Monitoring dialog.](<../../_media/anomaly_detection_monitor_by_slice_63867_c900ea.png>)
2. In the **Add slices** pane, select up to three columns to slice by, then click **Save slices**.

   ![Add slices pane showing a schema column tree with columns selected.](<../../_media/anomaly_detection_add_slices_436d5c_47e81f.png>)
3. Click **Save**. The selected columns appear under **Monitor by slice**. To change them later, click **Edit**.

   ![Monitor by slice section listing the configured slice columns.](<../../_media/anomaly_detection_monitor_by_slice_confi_7ad46e.png>)
