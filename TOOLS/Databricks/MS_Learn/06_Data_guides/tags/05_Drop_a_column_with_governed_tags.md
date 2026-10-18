---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/tags/05_Drop_a_column_with_governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Unity Catalog securable objects - Drop a column with governed tags

[← Add and update tags](<04_Add_and_update_tags.md>) · [Retrieve tag information from information schema tables →](<06_Retrieve_tag_information_from_info.md>) · section 5/6 of [Apply tags to Unity Catalog securable objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to apply tags in Unity Catalog. Tagging is useful for organizing and categorizing securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you drop a column that has one or more governed tags assigned, the drop operation fails. To drop a tagged column, you must first remove all governed tags from it. Follow this sequence to prevent potential data leaks.

1. Drop the tag:

   ```sql
   UNSET TAG ON COLUMN <catalog>.<schema>.<table>.<column> <tag_key>;
   ```
2. Drop the column:

   ```sql
   ALTER TABLE <catalog>.<schema>.<table>
     DROP COLUMN <column>;
   ```

To permanently delete the column’s data, follow the steps in [Drop columns](<../../21_Tables/update_schema/01_Manual_schema_changes.md#drop-columns>). Otherwise, time travel might expose the data.

Note

Unlike other Unity Catalog tables, column tags on foreign tables are automatically dropped when a foreign table column is dropped on the foreign data source, and that metadata change is reflected in Unity Catalog.

## Use tags to search for Unity Catalog objects

In the Azure Databricks workspace search bar, you can use tag keys and tag values to search for supported objects. For details, see [Use tags to search](<../../05_Workspace_UI/search/_index.md>).
