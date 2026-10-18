---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_custom_classifiers/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom classifiers - Limitations

[← Manage custom classifiers](<02_Manage_custom_classifiers.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Custom classifiers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to define and use custom classifiers to detect organization-specific sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- You can create a maximum of 50 custom classifiers per metastore.
- Each custom classifier must have a description, sample columns, or both. You can reference a maximum of 10 sample columns.
- Governed tag naming is subject to [Tag Policy rules](<../governed_tags/_index.md>).
- Custom classifiers apply to all Data Classification-enabled catalogs in the metastore. Per-catalog or per-schema scoping is not supported.
- The governed tag used by a custom classifier cannot be changed after creation. To use a different tag, delete and recreate the custom classifier.
- New and updated custom classifiers apply only to subsequent Data Classification scans. Existing scan results are not automatically reclassified, so detections for previously scanned data appear after the next scan completes.
- All Data Classification limitations apply to custom classifiers as well, including supported table types. See [Limitations](<../data_classification/06_View_Data_Classification_expenses.md#limitations>).
