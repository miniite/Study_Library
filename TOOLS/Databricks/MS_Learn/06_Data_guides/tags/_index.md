---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Unity Catalog securable objects

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to apply tags in Unity Catalog. Tagging is useful for organizing and categorizing securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows how to apply tags to Unity Catalog securable objects.

Tags are attributes that include keys and optional values that you can use to organize and categorize securable objects in Unity Catalog. Using tags also simplifies the search and discovery of tables and views using the workspace search functionality.

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.

## Sections (read in order)

1. [Supported securable objects](<01_Supported_securable_objects.md>)
2. [Governed tags](<02_Governed_tags.md>)
3. [Constraints](<03_Constraints.md>)
4. [Add and update tags](<04_Add_and_update_tags.md>)
5. [Drop a column with governed tags](<05_Drop_a_column_with_governed_tags.md>)
6. [Retrieve tag information from information schema tables](<06_Retrieve_tag_information_from_info.md>)
