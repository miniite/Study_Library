---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/tags/06_Retrieve_tag_information_from_info"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Unity Catalog securable objects - Retrieve tag information from information schema tables

[← Drop a column with governed tags](<05_Drop_a_column_with_governed_tags.md>) · [overview ↑](<_index.md>) · section 6/6 of [Apply tags to Unity Catalog securable objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to apply tags in Unity Catalog. Tagging is useful for organizing and categorizing securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each catalog created in Unity Catalog includes an `INFORMATION_SCHEMA`. This schema includes tables that describe the objects known to the schema's catalog. You must have the appropriate privileges to view the schema information.

Query the following to retrieve tag information:

- [INFORMATION\_SCHEMA.CATALOG\_TAGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/catalog_tags)
- [INFORMATION\_SCHEMA.COLUMN\_TAGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/column_tags)
- [INFORMATION\_SCHEMA.SCHEMA\_TAGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/schema_tags)
- [INFORMATION\_SCHEMA.TABLE\_TAGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/table_tags)
- [INFORMATION\_SCHEMA.VOLUME\_TAGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/volume_tags)

For more information, see [Information schema](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-information-schema).
