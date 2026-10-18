---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/variant"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query variant data

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to query semi-structured data stored as VARIANT with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how you can query and transform semi-structured data stored as `VARIANT`. The `VARIANT` data type is available in Databricks Runtime 15.4 and above.

Azure Databricks recommends using `VARIANT` over JSON strings for semi-structured data. For users currently using JSON strings looking to migrate, see [How is variant different than JSON strings?](<../variant_json_diff.md>).

To query semi-structured data stored as JSON strings, see [Query JSON strings](<../json_7fa334/_index.md>).

Note

`VARIANT` columns cannot be used for clustering keys, partitions, or Z-order keys. The `VARIANT` data type cannot be used for comparisons, grouping, ordering, and set operations. For a full list of limitations, see [Limitations](<../../21_Tables/variant.md#limitations>).

## Sections (read in order)

1. [Create a table with a variant column](<01_Create_a_table_with_a_variant_colu.md>)
2. [Query fields in a variant column](<02_Query_fields_in_a_variant_column.md>)
3. [Return the schema of a variant](<03_Return_the_schema_of_a_variant.md>)
4. [Flatten variant objects and arrays](<04_Flatten_variant_objects_and_arrays.md>)
5. [Variant type casting rules](<05_Variant_type_casting_rules.md>)
6. [Variant null rules](<06_Variant_null_rules.md>)
