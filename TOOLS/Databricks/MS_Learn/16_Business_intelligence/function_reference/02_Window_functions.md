---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/02_Window_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - Window functions

[← Aggregate functions](<01_Aggregate_functions.md>) · [Arithmetic operations →](<03_Arithmetic_operations.md>) · section 2/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scalar window functions, native to SQL, perform calculations across a set of rows that are related to the current row. In addition to [aggregate functions](#aggregate-functions), scalar window functions can be used with ranking and analytic functions. For detailed syntax and usage, see [Window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-window-functions).

### Ranking window functions

All ranking window functions are supported in custom calculations. These functions assign ranks or positions to rows within a partition. For complete syntax and examples, see [ranking window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#ranking-window-functions).

| Function | Description |
| --- | --- |
| [dense\_rank()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/dense_rank) | Returns the rank of a value compared to all values in the partition. |
| [ntile(n)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ntile) | Divides the rows for each window partition into n buckets ranging from 1 to at most `n`. |
| [percent\_rank()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/percent_rank) | Computes the percentage ranking of a value within the partition. |
| [rank()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/rank) | Returns the rank of a value compared to all values in the partition. |
| [row\_number()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/row_number) | Assigns a unique, sequential number to each row, starting with one, according to the ordering of rows within the window partition. |

### Analytic window functions

All analytic window functions are supported in custom calculations. These functions access values from other rows in the window. For complete syntax and examples, see [analytic window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#analytic-window-functions).

| Function | Description |
| --- | --- |
| [cume\_dist()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/cume_dist) | Returns the position of a value relative to all values in the partition. |
| [lag(expr [, offset [, default]])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lag) | Returns the value of `expr` from a preceding row within the partition. |
| [lead(expr [, offset [, default]])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lead) | Returns the value of `expr` from a subsequent row within the partition. |
| [nth\_value(expr, offset [, ignoreNulls])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/nth_value) | Returns the value of `expr` at a specific `offset` in the window. |
