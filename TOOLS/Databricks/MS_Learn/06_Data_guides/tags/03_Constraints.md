---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/tags/03_Constraints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Unity Catalog securable objects - Constraints

[← Governed tags](<02_Governed_tags.md>) · [Add and update tags →](<04_Add_and_update_tags.md>) · section 3/6 of [Apply tags to Unity Catalog securable objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to apply tags in Unity Catalog. Tagging is useful for organizing and categorizing securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following is a list of tag constraints:

- Tag keys are case sensitive. For example, `Sales` and `sales` are two distinct tags.
- You can assign a maximum of 50 tags to a single securable object (table or column).
- A table can have at most 1,000 column tags in total across all its columns.
- The maximum length of a tag key is 256 characters.
- The maximum length of a tag value is 256 characters.
- The following characters are not allowed in tag keys:

  `. , - = / :`
- Trailing and leading spaces are not allowed in tag keys or values.
- Tag search requires exact term matching.
- You cannot assign tags to multiple columns in a single `ALTER TABLE` command. You must assign tags to each column separately. This differs from the `COMMENT` clause, which does support multiple columns in one command.
