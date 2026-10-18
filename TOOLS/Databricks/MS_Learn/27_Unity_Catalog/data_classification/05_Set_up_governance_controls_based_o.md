---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification/05_Set_up_governance_controls_based_o"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Classification - Set up governance controls based on data classification results

[← View classification results](<04_View_classification_results.md>) · [View Data Classification expenses →](<06_View_Data_Classification_expenses.md>) · section 5/6 of [Data Classification](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to automatically classify and tag sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Mask sensitive data using an ABAC policy

Databricks recommends using [Attribute-based access control in Unity Catalog](<../abac.md>) to create governance controls based on data classification results.

To create a policy from the Data Classification results page, click **Review** for a classification tag, open the **User Access** tab, and click **New policy**. The policy form is pre-filled to mask columns with the classification tag being reviewed. To mask the data, specify any masking function registered in Unity Catalog and click **Save**.

You can also create a policy that covers multiple classification tags, by changing **When column** to **meets condition** and providing multiple tags.

For example, to create a policy called "Confidential" which masks any name, email, or phone number, set the **meets condition** to `has_tag("class.name") OR has_tag("class.email_address") OR has_tag("class.phone_number")`.

### GDPR discovery and deletion

This example notebook shows how you can use data classification to assist with data discovery and deletion for GDPR compliance.

#### GDPR discovery and deletion using data classification notebook

[Get notebook](https://docs.databricks.com/notebooks/source/gdpr-discovery-deletion.html)

## How to handle incorrect tags

If a classification is incorrect, exclude the detection from the review panel. Excluding a detection removes the tag, prevents it from being reapplied, and improves the accuracy of future scans. See [Exclude detections](#exclude-detections).

## Scan errors

If any errors occur during the scan, an **Errors** button appears at the upper right of the results table.

![Results page with Errors button at the upper right of the table.](<../../_media/data_classification_errors_button_87bba0_50b9ea.png>)

Click the button to display the tables that failed the scan and associated error messages.

![Data classification table scan errors.](<../../_media/data_classification_errors_1c955f_02bb76.png>)

By default, failures that occurred for individual tables are skipped and retried the following day.
