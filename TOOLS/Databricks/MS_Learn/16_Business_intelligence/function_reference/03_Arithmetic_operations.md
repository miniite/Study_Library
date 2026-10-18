---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/03_Arithmetic_operations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - Arithmetic operations

[← Window functions](<02_Window_functions.md>) · [Boolean functions and operators →](<04_Boolean_functions_and_operators.md>) · section 3/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can combine expressions with the following arithmetic operations:

| Operation | Description |
| --- | --- |
| [expr1 % expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/percentsign) | Returns the remainder of dividing `expr1` by `expr2`. |
| [multiplier \* multiplicand](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/asterisksign) | Returns the product of two expressions. |
| [expr1 + expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/plussign) | Returns the sum of `expr1` and `expr2`. |
| [+ expr](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/plussignunary) | Returns the value of the expression. |
| [expr1 - expr2](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/minussign) | Returns the difference when subtracting `expr2` from `expr1`. |
| [- expr](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/minussignunary) | Returns the negated value of the expression. |
| [dividend / divisor](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/slashsign) | Returns the result of dividing the dividend by the divisor. |
| [dividend div divisor](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/div) | Returns the integral part of the division of `dividend` by `divisor`. |
| [abs(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/abs) | Returns the absolute value of the numeric expression. |
| [acos(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/acos) | Returns the inverse cosine (arc cosine) of `expr`. |
| [asin(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/asin) | Returns the inverse sine (arc sine) of `expr`. |
| [bround(expr [, d])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bround) | Returns `expr` rounded to `d` decimal places using HALF\_EVEN rounding mode. |
| [ceil(expr) or ceiling(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ceil) | Returns the smallest integer not smaller than `expr`. |
| [cos(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/cos) | Returns the cosine of `expr`. |
| [exp(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/exp) | Returns e raised to the power of `expr`. |
| [floor(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/floor) | Returns the largest integer not greater than `expr`. |
| [ln(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ln) | Returns the natural logarithm of the expression. |
| [log(base, expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/log) | Returns the logarithm of `expr` with the specified `base`. |
| [log10(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/log10) | Returns the base-10 logarithm of the expression. |
| [mod(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/mod) | Returns the remainder of dividing `expr1` by `expr2`. |
| [nullifzero(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/nullifzero) | Returns `NULL` if `expr` is 0, otherwise returns `expr`. |
| [pi()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/pi) | Returns the value of pi. |
| [pmod(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/pmod) | Returns the positive value of `expr1` mod `expr2`. |
| [pow(expr1, expr2) or power(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/power) | Returns the result of `expr1` raised to the power of `expr2`. |
| [radians(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/radians) | Converts degrees to radians. |
| [rand([seed])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/rand) | Returns a random value with uniform distribution in the range from 0 (inclusive) to 1 (exclusive). |
| [round(expr [, d])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/round) | Returns `expr` rounded to `d` decimal places using HALF\_UP rounding mode. |
| [sign(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/sign) | Returns the sign of the numeric expression. |
| [sin(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/sin) | Returns the sine of `expr`. |
| [sqrt(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/sqrt) | Returns the square root of `expr`. |
| [try\_add(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_add) | Adds two values. If an error occurs, returns `NULL`. |
| [try\_divide(dividend, divisor)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_divide) | Divides the dividend by the divisor. If an error occurs, returns `NULL`. |
| [try\_multiply(multiplier, multiplicand)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_multiply) | Multiplies two numbers. If an error occurs, returns `NULL`. |
| [try\_subtract(expr1, expr2)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_subtract) | Subtracts `expr2` from `expr1`. If an error occurs, returns `NULL`. |
| [zeroifnull(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/zeroifnull) | Returns 0 if `expr` is `NULL`, otherwise returns `expr`. |
