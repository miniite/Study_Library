---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/json_7fa334"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query JSON strings

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to easily query semi-structured JSON string data with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the Databricks SQL operators you can use to query and transform semi-structured data stored as JSON strings.

Note

This feature lets you read semi-structured data without flattening the files. However, for optimal read query performance Databricks recommends that you extract nested columns with the correct data types.

You extract a column from fields containing JSON strings using the syntax `<column-name>:<extraction-path>`, where `<column-name>` is the string column name and `<extraction-path>` is the path to the field to extract. The returned results are strings.

## Sections (read in order)

1. [Create a table with highly nested data](<01_Create_a_table_with_highly_nested.md>)
2. [Extract a top-level column](<02_Extract_a_top_level_column.md>)
3. [Extract values from arrays](<03_Extract_values_from_arrays.md>)
4. [Cast values](<04_Cast_values.md>)
