---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_custom_classifiers/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom classifiers - Troubleshooting

[← Limitations](<03_Limitations.md>) · [overview ↑](<_index.md>) · section 4/4 of [Custom classifiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to define and use custom classifiers to detect organization-specific sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following topics help you troubleshoot common issues with custom classifiers.

### A custom classifier is suspended

If a custom classifier can no longer produce detections, Azure Databricks suspends it and shows a warning on the Data Classification results page. The warning states the reason. A suspended custom classifier produces no new detections.

![Warning showing that one or more custom classifiers are suspended.](<../../_media/data_classification_custom_classifier_su_5cc0f6.png>)

Azure Databricks suspends a custom classifier for the following reasons:

- The governed tag is no longer valid. The governed tag or tag value was deleted, or the tag is missing a required value. Restore the tag or value, or delete the custom classifier and create a new one with a valid tag. Editing the description or sample columns doesn't resolve this suspension.
- Azure Databricks cannot generate a detection rule from the description and sample columns you provided. Edit the custom classifier to refine the description or replace sample columns that are inaccessible or not representative, then save to regenerate the classifier.

### Permission denied when creating or listing custom classifiers

You must be a metastore admin or have `MANAGE` on the governed tag the classifier uses. See [Requirements](#requirements).

### Cannot select a sample column

You must have `SELECT` on the table that contains the column. If you do not have `SELECT` on the table, ask the table owner to grant it, or choose a different column.

## Additional resources

- [Data Classification](<../data_classification/_index.md>)
- [Supported classification tags](<../data_classification_tags/_index.md>)
- [Governed tags](<../governed_tags/_index.md>)
- [Attribute-based access control in Unity Catalog](<../abac.md>)
- [Data classification system table reference](<../../25_Administration/data_classification.md>)
