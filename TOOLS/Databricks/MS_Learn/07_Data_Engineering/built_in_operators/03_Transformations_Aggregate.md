---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/03_Transformations_Aggregate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Aggregate

[← AI Function](<02_AI_Function.md>) · [Transformations - Combine →](<04_Transformations_Combine.md>) · section 3/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Summarizes rows by grouping data and computing aggregate values.

| Field | Description |
| --- | --- |
| Aggregate by | Select a column, select an aggregation function, and provide a name for the output column. Click **+ Add aggregation** to add more. Supported functions: `AVG`, `COUNT`, `COUNT DISTINCT`, `MAX`, `MEAN`, `MEDIAN`, `MIN`, `PERCENTILE`, `STDDEV`, `SUM`, `VARIANCE`. |
| Group by | Select the columns to group by. Click **+ Add grouping** to add more. Columns used in **Group by** are automatically included in the output. |
