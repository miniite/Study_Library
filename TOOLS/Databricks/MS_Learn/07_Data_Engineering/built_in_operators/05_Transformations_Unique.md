---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/05_Transformations_Unique"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Unique

[← Transformations - Combine](<04_Transformations_Combine.md>) · [Transformations - Filter →](<06_Transformations_Filter.md>) · section 5/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Removes duplicate rows from the input data. By default, the operator deduplicates across all columns. You can instead choose a subset of columns as the key, and order the rows to control which duplicate is kept.

| Field | Description |
| --- | --- |
| Unique by | Select **All columns** to remove rows that are identical across every column, or **Selected columns** to remove rows that are duplicates across only the columns you choose as the key. |
| Order by | Optional: select one or more columns and a sort direction to control which row is kept for each set of duplicates. If you don't set an order, the operator keeps the first row it encounters. |
