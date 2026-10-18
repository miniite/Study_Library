---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tag_propagation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tag propagation

**Learn page, split into 5 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how tag propagation automatically applies governed tags to derived tables and views based on lineage, keeping classification and ABAC consistent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Tag propagation** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

This page explains tag propagation, which automatically applies a governed tag to tables and views derived from a tagged source through a [supported operation](#supported-operations). For an overview of governed tags, see [Governed tags](<../governed_tags/_index.md>). To enable propagation for a tag, see [Enable tag propagation](#enable).

## Sections (read in order)

1. [What is tag propagation?](<01_What_is_tag_propagation.md>)
2. [How tag propagation works](<02_How_tag_propagation_works.md>)
3. [Permissions](<03_Permissions.md>)
4. [Enable tag propagation for a governed tag](<04_Enable_tag_propagation_for_a_gover.md>)
5. [Limitations](<05_Limitations.md>)
