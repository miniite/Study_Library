---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/13_Transformations_Select"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Select

[← Transformations - SQL](<12_Transformations_SQL.md>) · [Transformations - Prepare →](<14_Transformations_Prepare.md>) · section 13/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Selects, renames, and reorders columns from the input data.

| Field | Description |
| --- | --- |
| Include or exclude columns | Select **Start with all columns** or **Start with no columns**, then use the checkboxes to include or exclude individual columns. Drag columns to reorder them. |
| Rename a column | Type a new name in the **Rename** field next to any column. |
| Select columns dynamically | Instead of choosing columns individually, select columns by a rule so the output adapts as the input schema changes. Choose whether to **Keep matching columns** or **Remove matching columns**, then match columns by:   - **Column data type**: Select one or more types, such as Boolean, Integer, Float/Double, Decimal, String, Date, Timestamp, or Binary. - **Column name**: Match names that start with, end with, contain, or match a regular expression. Turn on **Case sensitive** to match case exactly. - **Formula**: Write a Boolean expression that is evaluated for each column against its metadata, using fields such as `Name`, `Type`, and `IsNumeric`. For example, `IsNumeric AND Name LIKE '%_id'` matches numeric columns whose name ends in `_id`. |
