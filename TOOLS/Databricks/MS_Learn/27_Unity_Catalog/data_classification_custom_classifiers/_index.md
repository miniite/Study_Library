---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification_custom_classifiers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom classifiers

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to define and use custom classifiers to detect organization-specific sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification-custom-classifiers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page describes how to create and manage custom classifiers for Databricks Data Classification in Unity Catalog. Custom classifiers extend the [built-in classification system](<../data_classification/_index.md>) so you can detect sensitive data that is specific to your organization, such as internal employee IDs, proprietary product codes, vendor identifiers, or partner account numbers.

To create a custom classifier, you first select a [governed tag](<../governed_tags/_index.md>). Then, describe the data to detect, provide sample columns that contain representative values, or both. Azure Databricks generates a preview of what the classifier detects so you can review it before you save. Data Classification then detects this classifier during its regular scans.

Note

Custom classifiers detect column-level sensitive data during classification scans. To assign governed tags to whole tables and volumes, such as a table-level sensitivity tier, [automate tag assignment](<../automate_tag_assignment/_index.md>) (beta) instead.

Using custom classifiers, you can:

- **Tag organization-specific data**: Detect and configure auto-tagging for data types that are unique to your organization, such as employee IDs, partner codes, or internal account numbers.
- **Extend governance controls**: Apply [ABAC column-level masks](<../core_concepts/_index.md>) to sensitive data.

Note

Custom classifier configuration and the detection metadata that Azure Databricks generates from your sample columns are encrypted at rest. You can use a [customer-managed key (CMK)](<../../26_Security_compliance/cmek_unity_catalog.md>) on your system catalog to manage the encryption key. Configuring a CMK on the system catalog encrypts all data in the system catalog, not just custom classifier data.

![Configure a customer-managed key on the system catalog in Catalog Explorer.](<../../_media/data_classification_custom_classifier_sy_1e5594.png>)

## Sections (read in order)

1. [Requirements + Create a custom classifier](<01_Requirements_Create_a_custom_class.md>)
2. [Manage custom classifiers](<02_Manage_custom_classifiers.md>)
3. [Limitations](<03_Limitations.md>)
4. [Troubleshooting](<04_Troubleshooting.md>)
