---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/06_Transformations_Filter"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Filter

[← Transformations - Unique](<05_Transformations_Unique.md>) · [Transformations - Guardrails →](<07_Transformations_Guardrails.md>) · section 6/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Splits rows based on whether they meet one or more conditions, using a graphical condition builder.

| Field | Description |
| --- | --- |
| Condition | For each condition, select a *column*, a *condition type*, and a *value* to conditionally match. Supported condition types:   - Is equal to / Is not equal to - Is one of / Is not one of - Contains / Does not contain - Starts with / Does not start with - Ends with / Does not end with - Greater than / Less than - Is null / Is not null   For conditions on date columns, the date picker supports navigating across years and months. When a condition matches against a column's values (for example, **Is one of**), the value list shows a sample of the column's distinct values based on the input. Select **Load more** to fetch additional values on demand. |

The Filter operator has two outputs so you can branch data based on whether it meets the conditions:

| Output | Description |
| --- | --- |
| Included | Rows that meet the filter conditions. |
| Excluded | Rows that don't meet the filter conditions, including rows where the condition evaluates to null. |
