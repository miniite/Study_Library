---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tag_propagation/04_Enable_tag_propagation_for_a_gover"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tag propagation - Enable tag propagation for a governed tag

[← Permissions](<03_Permissions.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Tag propagation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how tag propagation automatically applies governed tags to derived tables and views based on lineage, keeping classification and ABAC consistent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable propagation for a governed tag, you must have `MANAGE` on that tag. Propagation is configured per tag, so repeat these steps for each governed tag you want to propagate.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the ![Shield icon.](<../../_media/shieldicon_c07121_a04be1.svg>) **Govern** button.
3. In the dropdown menu, click **Governed Tags**.
4. Select the governed tag you want to propagate.
5. Click **Configure** to open the **Configure tag propagation** dialog.
6. Turn on the **Tag propagation** toggle.
7. For a tag with allowed values, select a **Default propagation value**. Azure Databricks applies this value when propagation results in a [conflict](#conflict-resolution).

   ![The Configure tag propagation dialog with the Tag propagation toggle on and the Default propagation value dropdown open, showing the tag's allowed values.](<../../_media/configure_tag_propagation_6612bf_aa445b.png>)
8. Click **Save**.

Note

Propagation is asynchronous but runs shortly after an operation completes, so there is usually only a brief delay before its tags appear on the derived object. During this short window, ABAC policies that reference the propagated tag are not enforced on the derived object until the tag appears.
