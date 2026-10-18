---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/05_Cast_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - Cast functions

[← Boolean functions and operators](<04_Boolean_functions_and_operators.md>) · [Date, timestamp, and interval functions →](<06_Date_timestamp_and_interval_functi.md>) · section 5/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following functions to cast values to a specified type:

| Function | Description |
| --- | --- |
| [expr :: type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/coloncolonsign) | Casts the value `expr` to the target data type `type`. |
| [bigint(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/bigint) | Casts the value `expr` to `BIGINT`. |
| [boolean(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/boolean) | Casts the value `expr` to `BOOLEAN`. |
| [cast(expr AS type)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/cast) | Casts the value `expr` to the target data type `type`. |
| [date(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date) | Casts the value `expr` to `DATE`. |
| [decimal(expr [, p [, s]])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/decimal) | Casts the value `expr` to `DECIMAL` with precision `p` and scale `s`. |
| [double(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/double) | Casts the value `expr` to `DOUBLE`. |
| [float(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/float) | Casts the value `expr` to `FLOAT`. |
| [int(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/int) | Casts the value `expr` to `INT`. |
| [string(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/string) | Casts the value `expr` to `STRING`. |
| [timestamp(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestamp) | Casts the value `expr` to `TIMESTAMP`. |
| [to\_date(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_date) | Converts the `expr` with the `fmt` to a date. |
| [to\_timestamp(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_timestamp) | Converts the `expr` with the `fmt` to a timestamp. |
| [try\_cast(expr AS type)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_cast) | Casts the value `expr` to the target data type `type` safely. |
| [try\_to\_timestamp(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_to_timestamp) | Parses the `expr` with the `fmt` to a timestamp safely. |
