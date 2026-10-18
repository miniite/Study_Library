---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/01_Aggregate_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - Aggregate functions

[← overview](<_index.md>) · [Window functions →](<02_Window_functions.md>) · section 1/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All calculated measures must be aggregated. The following aggregation operations are supported:

Note

Use the `DISTINCT` keyword in aggregate functions to include only unique values in the aggregation. Additionally, the `FILTER(WHERE condition)` clause can be appended to any aggregate function to limit the values that are included in the calculation.

Aggregate functions can also be used with window function syntax (OVER clause) or AGGREGATE OVER syntax to create [level of detail expressions](<../level_of_detail/_index.md>).

| Function | Description |
| --- | --- |
| [any(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/any) | Returns `true` if at least one value of `expr` in the group is `true`. |
| [any\_value(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/any_value) | Returns some value of `expr` for a group of rows. |
| [approx\_count\_distinct(expr[, relativeSD])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_count_distinct) | Returns the estimated number of distinct values in `expr`. |
| [approx\_percentile ([ALL | DISTINCT] expr, percentile [, accuracy])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/approx_percentile) | Returns the approximate percentile value of `expr` at the specified percentile. |
| [avg(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/avg) | Returns the calculated mean in a column or expression. |
| [bool\_or(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bool_or) | Returns `true` if at least one value of `expr` is `true`. |
| [corr(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/corr) | Returns the Pearson correlation coefficient between `expr1` and `expr2`. |
| [count(\*)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/count) | Returns the number of rows in a group. |
| [count(DISTINCT expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/count) | Returns the number of unique rows in a group. |
| [count\_if(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/count_if) | Returns the count of rows that satisfy a given condition. |
| [first(expr [, ignoreNull])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/first) | Returns the first value of `expr` for a group. |
| [first\_value(expr [, ignoreNull])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/first_value) | Returns the first value of `expr` for a group. |
| [last(expr [, ignoreNull])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last) | Returns the last value of `expr` for the group. |
| [last\_value(expr [, ignoreNull])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last_value) | Returns the last value of `expr` for the group. |
| [listagg(expr [, delimiter])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/listagg) | Returns the concatenation of non-null values in the group. |
| [max(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/max) | Returns the maximum value in a column or expression. |
| [max\_by(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/max_by) | Returns the value of `expr1` associated with the maximum value of `expr2`. |
| [mean(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/mean) | Returns the calculated mean in a column or expression. |
| [median(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/median) | Returns the median of a set of values. |
| [min(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/min) | Returns the minimum value in a column or expression. |
| [min\_by(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/min_by) | Returns the value of `expr1` associated with the minimum value of `expr2`. |
| [mode(expr [, deterministic ])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/mode) | Returns the most frequent value for `expr`. |
| [percentile(expr, percentage [, frequency])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/percentile) | Returns the exact percentile value of `expr` at the specified percentile in a group. |
| [percentile\_approx(expr, percentage [, accuracy])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/percentile_approx) | Returns the approximate percentile value of `expr` at the specified percentile. |
| [regr\_slope(y, x)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regr_slope) | Returns the slope of the linear regression line for non-null pairs in a group. |
| [some(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/some) | Returns `true` if at least one value of `expr` in the group is `true`. |
| [std(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/std) | Returns the standard deviation of a set of values. |
| [stddev(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/stddev) | Returns the standard deviation of a set of values. |
| [stddev\_pop(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/stddev_pop) | Returns the population standard deviation of a set of values. |
| [stddev\_samp(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/stddev_samp) | Returns the sample standard deviation of a set of values. |
| [string\_agg(expr [, delimiter])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/string_agg) | Returns the concatenation of non-null string values in the group. |
| [sum(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/sum) | Returns the total of values in a column or expression. |
| [variance(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/variance) | Returns the variance of a set of values. |
