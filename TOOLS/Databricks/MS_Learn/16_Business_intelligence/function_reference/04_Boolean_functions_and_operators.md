---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/04_Boolean_functions_and_operators"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - Boolean functions and operators

[← Arithmetic operations](<03_Arithmetic_operations.md>) · [Cast functions →](<05_Cast_functions.md>) · section 4/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom calculations support basic comparison and Boolean operators. The following operators and functions are supported:

| Operation | Description |
| --- | --- |
| [expr1 != expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bangeqsign) | Returns `true` if `expr1` is not equal to `expr2`. |
| [!expr](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/not) | Logical not. |
| [expr1 & expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bit_and) | Returns the bitwise AND of `expr1` and `expr2`. |
| [expr1 && expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/and) | Returns `true` if both `expr1` and `expr2` are `true`. |
| [expr1 <=> expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lteqgtsign) | Returns same result as the equal operator for non-null operands, but returns `true` if both are `null`, and `false` if one is `null`. |
| [expr1 <> expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ltgtsign) | Returns `true` if `expr1` is not equal to `expr2`. |
| [expr1 < expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ltsign) | Returns `true` if `expr1` is less than `expr2`. |
| [expr1 <= expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/lteqsign) | Returns `true` if `expr1` is less than or equal to `expr2`. |
| [expr1 = expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/eqsign) | Returns `true` if `expr1` equals `expr2`. |
| [expr1 == expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/eqeqsign) | Returns `true` if `expr1` equals `expr2`. |
| [expr1 > expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/gtsign) | Returns `true` if `expr1` is greater than `expr2`. |
| [expr1 >= expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/gteqsign) | Returns `true` if `expr1` is greater than or equal to `expr2`. |
| [expr1 ^ expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/caretsign) | Returns the bitwise exclusive OR of `expr1` and `expr2`. |
| [expr1 | expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/pipesign) | Returns the bitwise OR of `expr1` and `expr2`. |
| [expr1 || expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/or) | Returns `true` if at least one of `expr1` or `expr2` is `true`. |
| [~expr](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/tildesign) | Returns the bitwise NOT of `expr`. |
| [expr1 and expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/and) | Returns `true` if both `expr1` and `expr2` are `true`. |
| [expr between lower and upper](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/between) | Tests whether `expr` falls within the specified range (special syntax). |
| [str ilike pattern](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ilike) | Returns `true` if `str` matches `pattern` (case-insensitive). Can also be used as `ilike(str, pattern [, escapeChar])`. |
| [expr in (value1, value2, ...)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/in) | Tests whether `expr` matches any value in a list (special syntax). |
| [isnan(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/isnan) | Returns `true` if `expr` is NaN (not a number). |
| [isnotnull(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/isnotnull) | Returns `true` if `expr` is not `NULL`. |
| [isnull(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/isnull) | Returns `true` if `expr` is `NULL`. |
| [str like pattern](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/like) | Returns `true` if `str` matches `pattern`. Can also be used as `like(str, pattern [, escapeChar])`. |
| [not expr](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/not) | Logical not (prefix operator). Can also be used as `not(expr)`. |
| [expr1 or expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/or) | Returns `true` if at least one of `expr1` or `expr2` is `true`. |
| [str regexp regexp](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp) | Returns `true` if `str` matches the regular expression `regexp`. |
| [regexp\_like(str, regexp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/regexp_like) | Returns `true` if `str` matches the regular expression `regexp`. |
| [str rlike regexp](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/rlike) | Returns `true` if `str` matches the regular expression `regexp`. |
