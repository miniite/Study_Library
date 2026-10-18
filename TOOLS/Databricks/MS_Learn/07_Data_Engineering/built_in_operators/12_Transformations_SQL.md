---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/12_Transformations_SQL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - SQL

[← Transformations - Sort](<11_Transformations_Sort.md>) · [Transformations - Select →](<13_Transformations_Select.md>) · section 12/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Writes custom SQL code for any transformation not covered by the other operators.

| Field | Description |
| --- | --- |
| SQL editor | Type a SQL `SELECT` statement. To reference the output of an input operator, use that operator's name as the table name in your query. For example: `SELECT COUNT(*)` `FROM aggregate_2` `WHERE 1 = 1` Click the Code icon. button to open the full SQL code pane and see how your statement fits into the complete workflow. |
| Parameters | To reference a visual data prep parameter, use named parameter marker syntax, such as `:environment`. Designer shows an example above the editor when you open the operator for editing. See [Parameters](<../what_is_lakeflow_designer.md#parameters>). |
