---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_custom_classifiers/01_Requirements_Create_a_custom_class"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom classifiers - Requirements + Create a custom classifier

[← overview](<_index.md>) · [Manage custom classifiers →](<02_Manage_custom_classifiers.md>) · section 1/4 of [Custom classifiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to define and use custom classifiers to detect organization-specific sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Data Classification must be enabled on at least one catalog in the metastore. See [Use data classification](<../data_classification/02_Use_data_classification.md#use-data-classification>).
- Your workspace must have [serverless compute](<../../18_Compute/serverless.md>) available (enabled by default in workspaces with Unity Catalog).
- To create, edit, or delete a custom classifier, you must be a metastore admin or have `MANAGE` on the governed tag the classifier uses. See [Manage permissions on governed tags](<../manage_permissions.md>).
- To select a sample column for the classifier, you must have `SELECT` on the table that contains it. Azure Databricks samples the column to generate the preview.

1. From the Data Classification results page, click **Manage custom classifiers**.

   ![Manage custom classifiers button on the Data Classification results page.](<../../_media/data_classification_custom_classifier_ma_f4925e.png>)
2. In the **Custom classifiers** side panel, click **Add classifier**.
3. **Select a tag**. Choose an existing governed tag, or create a new tag to define one inline. If the tag has allowed values, choose the specific value you want to detect.

   ![The Add custom classifier wizard with the Select a tag step active, showing the governed tag picker above the collapsed Define the classifier and Generate the classifier steps.](<../../_media/data_classification_custom_classifier_cr_6a601f.png>)
4. **Define the classifier**. Provide a description, sample columns, or both so Azure Databricks learns what to scan for:

   - In **Describe how to classify**, describe the data to detect in plain language, such as `Columns that store a person's contact details`.
   - Under **Select sample data columns**, browse the catalog tree and select up to 10 columns that contain representative values for the class.

   For how to write an effective description and choose good sample columns, see  [Define the classifier](#define-the-classifier-in-detail).

   ![The Define the classifier step of the Add custom classifier wizard, showing the Describe how to classify text field above the Select sample data columns catalog browser with two columns selected.](<../../_media/data_classification_custom_classifier_cr_53ef61.png>)
5. **Generate the classifier**. Azure Databricks generates a preview of what the classifier detects. To adjust the result, edit the description or sample columns and the preview regenerates. See  [Classifier preview](#classifier-preview).

   ![The Generate the classifier step of the Add custom classifier wizard, showing the generated Classifier preview with a plain-language summary and sample column cards that list column names and sample values.](<../../_media/data_classification_custom_classifier_pr_13d2c5.png>)
6. Click **Create**. This button stays disabled until a preview is generated.

Detections from the custom classifier typically appear on the results page within a few hours.

### Define the classifier

You define a custom classifier with a description, sample columns, or both.

Your description explains what the data represents, and directly affects how Azure Databricks generates the classifier. You can use the description to teach Azure Databricks to include or exclude matches (for example, "phone numbers that belong to individual customers, not public support or sales lines").

The sample columns help Azure Databricks learn the shape of the data to sample. You need the `SELECT` privilege on a table to use its columns as samples.

A custom classifier applies to **all** catalogs in the metastore that have Data Classification enabled. Per-catalog or per-schema scoping is not supported.

### Classifier preview

Before you save a custom classifier, Azure Databricks generates a preview so you can verify its detection rules. The preview describes what the classifier detects in plain language and shows sample matching column names and values.

The columns and values in the preview are AI-generated examples, not real table data. If the preview doesn't match what you want to detect, edit the description or sample columns to generate a new preview.
