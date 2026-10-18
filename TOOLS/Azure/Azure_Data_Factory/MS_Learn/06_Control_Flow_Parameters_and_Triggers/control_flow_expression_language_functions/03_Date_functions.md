---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/03_Date_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - Date functions

[← Examples](<02_Examples.md>) · [String functions →](<04_String_functions.md>) · section 3/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Date or time function | Task |
| --------------------- | ---- |
| [addDays](<_index.md>) | Add a number of days to a timestamp. |
| [addHours](<_index.md>) | Add a number of hours to a timestamp. |
| [addMinutes](<_index.md>) | Add a number of minutes to a timestamp. |
| [addSeconds](<_index.md>) | Add a number of seconds to a timestamp. |
| [addToTime](<_index.md>) | Add a number of time units to a timestamp. See also [getFutureTime](<_index.md>). |
| [convertFromUtc](<_index.md>) | Convert a timestamp from Universal Time Coordinated (UTC) to the target time zone. |
| [convertTimeZone](<_index.md>) | Convert a timestamp from the source time zone to the target time zone. |
| [convertToUtc](<_index.md>) | Convert a timestamp from the source time zone to Universal Time Coordinated (UTC). |
| [dayOfMonth](<_index.md>) | Return the day of the month component from a timestamp. |
| [dayOfWeek](<_index.md>) | Return the day of the week component from a timestamp. |
| [dayOfYear](<_index.md>) | Return the day of the year component from a timestamp. |
| [formatDateTime](<_index.md>) | Return the timestamp as a string in optional format. |
| [getFutureTime](<_index.md>) | Return the current timestamp plus the specified time units. See also [addToTime](<_index.md>). |
| [getPastTime](<_index.md>) | Return the current timestamp minus the specified time units. See also [subtractFromTime](<_index.md>). |
| [startOfDay](<_index.md>) | Return the start of the day for a timestamp. |
| [startOfHour](<_index.md>) | Return the start of the hour for a timestamp. |
| [startOfMonth](<_index.md>) | Return the start of the month for a timestamp. |
| [subtractFromTime](<_index.md>) | Subtract a number of time units from a timestamp. See also [getPastTime](<_index.md>). |
| [ticks](<_index.md>) | Return the `ticks` property value for a specified timestamp. |
| [utcNow](<_index.md>) | Return the current timestamp as a string. |
