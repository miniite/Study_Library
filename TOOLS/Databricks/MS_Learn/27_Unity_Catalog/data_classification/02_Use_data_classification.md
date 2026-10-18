---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification/02_Use_data_classification"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Classification - Use data classification

[← Requirements](<01_Requirements.md>) · [Classify views →](<03_Classify_views.md>) · section 2/6 of [Data Classification](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to automatically classify and tag sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable data classification for multiple catalogs at once from the results page, or configure individual catalogs with more granular schema-level control.

### Enable multiple catalogs

1. On the Data Classification results page, click **Configure**.
2. Select the catalogs you want to enable, or select all available catalogs in the workspace.
3. Click **Enable**.

Enabling all available catalogs does not automatically enable future catalogs. To classify a new catalog, return to the **Configure** dialog and enable it.

### Enable a single catalog with schema selection

To control which schemas in a catalog are scanned:

1. Navigate to the catalog and click the **Details** tab.

   ![Details tab for the catalog page in Catalog Explorer.](<../../_media/data_classification_details_tab_47a447_822469.png>)
2. Next to **Data Classification**, click the **Enable** button.
3. The **Data Classification** dialog appears. Use the **Schema scope** drop-down menu to choose which schemas to scan:

   - **All selected and future schemas** (default): Automatically scans existing schemas and any new schemas created in the future. Clear the checkbox next to any existing schema you want to exclude from scanning.
   - **Only selected schemas**: Scans only the schemas you select. New schemas are not scanned until you add them to the list.

   You can also select a **Usage policy**.

   ![Settings modal for Data Classification.](<../../_media/data_classification_enablement_f2698b_668fa9.png>)
4. Click **Save**.

This creates a background job that incrementally scans all tables in the catalog or selected schemas.

The classification engine relies on intelligent scanning to determine when to scan a table. New tables and columns in a catalog are typically scanned within 24 hours of being created.

### Manually trigger a full scan

After the initial scan, you can manually trigger a full scan at any time. A full scan re-evaluates every table in the schemas and catalogs where data classification is enabled. It does not scan schemas you excluded or did not select. The scan applies any newly configured classes to your existing and new data, and incurs compute costs similar to the initial scan.

To trigger a full scan for a catalog:

1. Navigate to the catalog and click the **Details** tab.
2. Next to **Data Classification**, click **View results** to open the Data Classification UI.
3. By default, the catalog is selected as the scope. Click **Trigger full scan**.

   ![Trigger full scan button in the Data Classification UI](<../../_media/data_classification_trigger_full_scan_79_727636.png>)
