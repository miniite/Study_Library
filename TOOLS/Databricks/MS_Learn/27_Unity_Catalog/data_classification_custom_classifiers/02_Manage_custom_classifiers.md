---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_custom_classifiers/02_Manage_custom_classifiers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom classifiers - Manage custom classifiers

[← Requirements + Create a custom classifier](<01_Requirements_Create_a_custom_class.md>) · [Limitations →](<03_Limitations.md>) · section 2/4 of [Custom classifiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to define and use custom classifiers to detect organization-specific sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Custom classifiers** side panel lists all custom classifiers configured for the metastore. From this panel, you can search by tag name, edit an existing classifier, or delete a classifier.

![Custom classifier list in the Custom classifiers side panel.](<../../_media/data_classification_custom_classifier_li_32f764.png>)

### Edit a custom classifier

To update an existing custom classifier:

1. In the **Custom classifiers** side panel, select the custom classifier you want to edit. The edit view shows the classifier's saved description, sample columns, and preview.
2. Edit the description, or add or remove sample columns. Azure Databricks regenerates the preview automatically.
3. If the preview is correct, click **Update**.

Existing detections from the previous configuration remain in place.

The governed tag and tag value cannot be changed after a custom classifier is created. To switch to a different tag, delete the custom classifier and create a new one.

### Delete a custom classifier

1. In the **Custom classifiers** side panel, select the custom classifier you want to delete.
2. Click **Delete**.
3. Confirm the deletion.

When you delete a custom classifier:

- No new detections are produced for that classifier.
- Existing detections are removed from the Data Classification results page.
- Tags that were already auto-applied to columns are not removed automatically.

## View custom classifier detections

To view custom classifier detections, follow the same steps as for built-in classifications. See [View classification results](<../data_classification/04_View_classification_results.md#view-classification-results>).
