---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/wrangling_functions/02_Adding_and_Transforming_Columns"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transformation functions in Power Query for data wrangling - Adding and Transforming Columns

[← Column Management + Row Filtering](<01_Column_Management_Row_Filtering.md>) · [Merging/Joining tables →](<03_Merging_Joining_tables.md>) · section 2/6 of [Transformation functions in Power Query for data wrangling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - An overview of available Data Wrangling functions in Azure Data Factory
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions](https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following M functions add or transform columns: [Table.AddColumn](https://learn.microsoft.com/en-us/powerquery-m/table-addcolumn), [Table.TransformColumns](https://learn.microsoft.com/en-us/powerquery-m/table-transformcolumns), [Table.ReplaceValue](https://learn.microsoft.com/en-us/powerquery-m/table-replacevalue), [Table.DuplicateColumn](https://learn.microsoft.com/en-us/powerquery-m/table-duplicatecolumn). Below are the supported transformation functions.

* Numeric arithmetic
* Text concatenation
* Date and Time Arithmetic (Arithmetic operators, [Date.AddDays](https://learn.microsoft.com/en-us/powerquery-m/date-adddays), [Date.AddMonths](https://learn.microsoft.com/en-us/powerquery-m/date-addmonths), [Date.AddQuarters](https://learn.microsoft.com/en-us/powerquery-m/date-addquarters), [Date.AddWeeks](https://learn.microsoft.com/en-us/powerquery-m/date-addweeks), [Date.AddYears](https://learn.microsoft.com/en-us/powerquery-m/date-addyears))
* Durations can be used for date and time arithmetic, but must be transformed into another type before written to a sink (Arithmetic operators, [#duration](https://learn.microsoft.com/en-us/powerquery-m/sharpduration), [Duration.Days](https://learn.microsoft.com/en-us/powerquery-m/duration-days), [Duration.Hours](https://learn.microsoft.com/en-us/powerquery-m/duration-hours), [Duration.Minutes](https://learn.microsoft.com/en-us/powerquery-m/duration-minutes), [Duration.Seconds](https://learn.microsoft.com/en-us/powerquery-m/duration-seconds), [Duration.TotalDays](https://learn.microsoft.com/en-us/powerquery-m/duration-totaldays), [Duration.TotalHours](https://learn.microsoft.com/en-us/powerquery-m/duration-totalhours), [Duration.TotalMinutes](https://learn.microsoft.com/en-us/powerquery-m/duration-totalminutes), [Duration.TotalSeconds](https://learn.microsoft.com/en-us/powerquery-m/duration-totalseconds))    
* Most standard, scientific, and trigonometric numeric functions (All functions under [Operations](https://learn.microsoft.com/en-us/powerquery-m/number-functions#operations), [Rounding](https://learn.microsoft.com/en-us/powerquery-m/number-functions#rounding), and [Trigonometry](https://learn.microsoft.com/en-us/powerquery-m/number-functions#trigonometry) *except* Number.Factorial, Number.Permutations, and Number.Combinations)
* Replacement ([Replacer.ReplaceText](https://learn.microsoft.com/en-us/powerquery-m/replacer-replacetext), [Replacer.ReplaceValue](https://learn.microsoft.com/en-us/powerquery-m/replacer-replacevalue), [Text.Replace](https://learn.microsoft.com/en-us/powerquery-m/text-replace), [Text.Remove](https://learn.microsoft.com/en-us/powerquery-m/text-remove))
* Positional text extraction ([Text.PositionOf](https://learn.microsoft.com/en-us/powerquery-m/text-positionof), [Text.Length](https://learn.microsoft.com/en-us/powerquery-m/text-length), [Text.Start](https://learn.microsoft.com/en-us/powerquery-m/text-start), [Text.End](https://learn.microsoft.com/en-us/powerquery-m/text-end), [Text.Middle](https://learn.microsoft.com/en-us/powerquery-m/text-middle), [Text.ReplaceRange](https://learn.microsoft.com/en-us/powerquery-m/text-replacerange), [Text.RemoveRange](https://learn.microsoft.com/en-us/powerquery-m/text-removerange))
* Basic text formatting ([Text.Lower](https://learn.microsoft.com/en-us/powerquery-m/text-lower), [Text.Upper](https://learn.microsoft.com/en-us/powerquery-m/text-upper),
 [Text.Trim](https://learn.microsoft.com/en-us/powerquery-m/text-trim)/[Start](https://learn.microsoft.com/en-us/powerquery-m/text-trimstart)/[End](https://learn.microsoft.com/en-us/powerquery-m/text-trimend), [Text.PadStart](https://learn.microsoft.com/en-us/powerquery-m/text-padstart)/[End](https://learn.microsoft.com/en-us/powerquery-m/text-padend), [Text.Reverse](https://learn.microsoft.com/en-us/powerquery-m/text-reverse))
* Date/Time Functions ([Date.Day](https://learn.microsoft.com/en-us/powerquery-m/date-day), [Date.Month](https://learn.microsoft.com/en-us/powerquery-m/date-month), [Date.Year](https://learn.microsoft.com/en-us/powerquery-m/date-year) [Time.Hour](https://learn.microsoft.com/en-us/powerquery-m/time-hour), [Time.Minute](https://learn.microsoft.com/en-us/powerquery-m/time-minute), [Time.Second](https://learn.microsoft.com/en-us/powerquery-m/time-second), [Date.DayOfWeek](https://learn.microsoft.com/en-us/powerquery-m/date-dayofweek), [Date.DayOfYear](https://learn.microsoft.com/en-us/powerquery-m/date-dayofyear), [Date.DaysInMonth](https://learn.microsoft.com/en-us/powerquery-m/date-daysinmonth))
* If expressions (but branches must have matching types)
* Row filters as a logical column
* Number, text, logical, date, and datetime constants
