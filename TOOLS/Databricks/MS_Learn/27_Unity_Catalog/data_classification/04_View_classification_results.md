---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification/04_View_classification_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Classification - View classification results

[← Classify views](<03_Classify_views.md>) · [Set up governance controls based on data classification results →](<05_Set_up_governance_controls_based_o.md>) · section 4/6 of [Data Classification](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to automatically classify and tag sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view classification results, click **View results** next to the **Data Classification** setting.

![View results button for Data Classification.](<../../_media/data_classification_see_results_ccc2e2_f7c6ae.png>)

This opens the Data Classification UI for the catalog. To view classification results, a serverless SQL warehouse is required.

You can also view aggregated results across all classified catalogs in the metastore by using the catalog selector at the upper left. Choose **All catalogs** from the drop-down menu.

Use the **Compliance framework** filter to limit the results to classifications associated with a specific compliance framework.

For each classification type, the table shows:

- **Detected columns**: The number of columns where the classification was detected.
- **Auto-tagging**: The tagging status for that classification — **Active** or **Inactive**. In the metastore view, a status of **Partially Active** indicates that tagging is enabled in some but not all catalogs.
- **Compliance framework**: The compliance frameworks associated with the classification. For details about the classifications included in each framework, see [Compliance framework reference](<../data_classification_tags/_index.md>).
- **Unmasked user access (last 7d)**: The percentage of users who accessed unmasked data of that classification over the last 7 days. Use this to assess the exposure of sensitive data across your organization.

![Results page showing table of detected classes.](<../../_media/data_classification_results_page_31101a_7fb741.png>)

### Review detections

To review the results for a specific classification type, click **Review** in the rightmost column. A panel appears with two tabs:

- **Detected Columns**: Displays the columns where the classification tag was detected with high confidence, ordered by most recent detection first. Also includes a **Detections over time** chart and a list of detected columns with sample values. Click any bar in the chart to see the specific detections for that date. Sample values appear only if you have the required permissions to view classification results.
- **User Access**: Lists all users who accessed columns with this classification tag, showing their email and username along with whether they have masked or unmasked access. Also shows any [attribute-based access control (ABAC)](<../abac.md>) policies assigned to this classification tag. When viewing results for a single catalog, you can create a new ABAC policy directly from the panel.

![Results showing columns with detected classifications.](<../../_media/data_classification_detected_7c11c8_b100dc.png>)

If any detected columns are incorrect, you can click the **Exclude** icon to the right of the entry. See [Exclude detections](#exclude-detections).

### Enable automatic tagging

If the identified columns match your expectations, you can enable automatic tagging for the classification tag. When automatic tagging is enabled, all existing and future detections of this classification are tagged.

You can configure automatic tagging at two levels:

- **Metastore level**: Enable or disable across all catalogs at once. You must be a metastore admin and have `ASSIGN` on the tag being applied.
- **Catalog level**: Enable or disable for the current catalog only. Catalog-level settings take precedence over the metastore-level setting. You must have `USE CATALOG` and `APPLY TAG` on the catalog, and `ASSIGN` on the tag being applied.

At the catalog level, automatic tagging has three states:

- **Default (inherited)**: The catalog inherits the tagging setting from the metastore level.
- **Active**: Tagging is explicitly enabled for this catalog, regardless of the metastore-level setting.
- **Inactive**: Tagging is explicitly disabled for this catalog, regardless of the metastore-level setting.

When you disable tagging, no future tags are applied, but existing tags are not removed.

Note

When you enable automatic tagging, tags are not backfilled immediately. They will be populated in the next scan, which should take effect within 24 hours. Subsequent classifications will be tagged immediately.

### Exclude detections

Important

Detection exclusions and their use to improve future classification accuracy are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

In the review panel, you can exclude individual column detections. Excluding a detection:

- Removes any existing classification tag from that column.
- Prevents future scans from reapplying the tag to that column.
- Provides feedback that improves the accuracy of future classification results.

To exclude a detection, click the **Exclude** icon for the corresponding column in the review panel. To re-include the detection, click the icon again.

![Excluding an individual column from detection.](<../../_media/data_classification_exclude_column_cb345_ba721d.png>)

### The results system table

Data classification creates a system table named `system.data_classification.results` to store results that by default are accessible only to the account admin. The account admin can share this table. The table is only accessible when you use serverless compute. For details about this table, see [Data classification system table reference](<../../25_Administration/data_classification.md>).

Important

The results table `system.data_classification.results` contains all classification results across the entire metastore and includes sample values from tables in each catalog. You should only share this table with users who are privileged to see metastore-wide classification results, including sample values.

Users with `SELECT` access to this table can also see sample values associated with detections on the Data Classification results page.
