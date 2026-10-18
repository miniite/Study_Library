---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/10_Transformations_Pivot"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Pivot

[← Transformations - Limit](<09_Transformations_Limit.md>) · [Transformations - Sort →](<11_Transformations_Sort.md>) · section 10/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reshapes tabular data in two directions. Use the tabs at the top of the configuration pane to select the mode.

#### Rows → Columns (pivot)

Turns distinct values in one column into new column headers, filled with aggregated values from another column.

| Field | Description |
| --- | --- |
| Pivot column | Select the column whose distinct values become the new headers. |
| Value & aggregation | Select the column whose values fill the pivoted cells, and select an aggregation function. The available functions depend on the selected column's data type:   - Numeric: `AVG`, `CONCAT`, `COUNT`, `FIRST`, `LAST`, `MAX`, `MEAN`, `MEDIAN`, `MIN`, `STDDEV`, `SUM`, `VARIANCE` - Text, date, and timestamp: `CONCAT`, `COUNT`, `FIRST`, `LAST`, `MAX`, `MIN` - Boolean: `ANY`, `CONCAT`, `COUNT`, `EVERY`, `FIRST`, `LAST`, `NONE` - Complex, binary, and geospatial: `COUNT`, `FIRST`, `LAST`   Configure how missing values are handled (for example, null or zero), if available in the pane. |

#### Columns → Rows (unpivot)

Folds one or more columns into rows.

| Field | Description |
| --- | --- |
| Unpivot columns | Select the columns to unpivot. |
| Key and value columns | Set names for the output key and value columns. |

#### Include columns

For either mode, select which columns stay in the output alongside the pivoted or unpivoted values, and drop columns you don't need before the transformation. Designer infers fixed (grouping) columns from the columns you don't assign to pivot, value, or unpivot roles.
