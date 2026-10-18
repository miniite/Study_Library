---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Governed tags

**Learn page, split into 4 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create governed tags, which automatically enforce policies that restrict the ability to create, manage, and use tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides an overview of governed tags in Azure Databricks. To create and manage governed tags, see [Create and manage governed tags](<../manage_governed_tags.md>). To apply tags, see [Apply tags to Unity Catalog securable objects](<../../06_Data_guides/tags/_index.md>).

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.

## Sections (read in order)

1. [What are governed tags?](<01_What_are_governed_tags.md>)
2. [Why use governed tags?](<02_Why_use_governed_tags.md>)
3. [How governed tags work](<03_How_governed_tags_work.md>)
4. [System governed tags](<04_System_governed_tags.md>)
