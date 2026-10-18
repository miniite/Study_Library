---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/08_Miscellaneous_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - Miscellaneous functions

[← String functions](<07_String_functions.md>) · [overview ↑](<_index.md>) · section 8/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following functions are also supported:

| Function | Description |
| --- | --- |
| [AGGREGATE OVER](<../custom_calculations/03_Define_calculations_over_a_window.md#aggregate-over-syntax>) | Calculates values across time ranges or other ordered sets for measures. |
| [CASE expr { WHEN opt1 THEN res1 } [...] [ELSE def] END](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/case) | Returns `resN` for the first `optN` that equals `expr` or `def` if none matches. |
| [CASE { WHEN cond1 THEN res1 } [...] [ELSE def] END](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/case) | Returns `resN` for the first `condN` evaluating to true, or `def` if none found. |
| [coalesce(expr1, expr2 [, ...])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/coalesce) | Returns the first non-null argument. |
| [decode(expr, search, result [, search, result]... [, default])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/decode) | Compares `expr` to each search value and returns the corresponding result. |
| [get\_json\_object(json\_txt, path)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/get_json_object) | Extracts a JSON object from `json_txt` at the specified `path`. |
| [greatest(expr [, ...])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/greatest) | Returns the greatest value of all parameters. |
| [hash(expr1 [, expr2 ...])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/hash) | Returns a hash value of the arguments. |
| [if(condition, true\_value, false\_value)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/if) | Returns `true_value` if `condition` is `true`, otherwise returns `false_value`. |
| [iff(condition, true\_value, false\_value)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/iff) | Returns `true_value` if `condition` is `true`, otherwise returns `false_value`. |
| [ifnull(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ifnull) | Returns `expr2` if `expr1` is `null`, or `expr1` otherwise. |
| [json\_array\_length(jsonArray)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/json_array_length) | Returns the number of elements in the outermost JSON array. |
| [least(expr [, ...])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/least) | Returns the least value of all parameters. |
| [monotonically\_increasing\_id()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/monotonically_increasing_id) | Returns monotonically increasing 64-bit integers. |
| [nullif(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/nullif) | Returns `NULL` if `expr1` equals `expr2`, otherwise returns `expr1`. |
| [nvl(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/nvl) | Returns `expr2` if `expr1` is `NULL`, or `expr1` otherwise. |
| [nvl2(expr1, expr2, expr3)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/nvl2) | Returns `expr2` if `expr1` is not `NULL`, or `expr3` otherwise. |
| [schema\_of\_json(json [, options])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/schema_of_json) | Returns the schema in the DDL format of the JSON string. |
