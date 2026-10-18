---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_date_time_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-date-time-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Date and time functions in mapping data flows

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-date-time-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about date and time functions in mapping data flow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-date-time-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-date-time-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about date and time functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Expression functions list

In Azure Data Factory and Azure Synapse Analytics pipelines, use date and time functions to express `datetime` values and manipulate them.

| Expression function | Task |
|-----|-----|
| [add](<data_flow_expressions_usage/_index.md>) | Adds a pair of strings or numbers. Adds a date to a number of days. Adds a duration to a time stamp. Appends one array of similar type to another. Same as the `+` operator.  |
| [addDays](<data_flow_expressions_usage/_index.md>) | Adds days to a date or time stamp. Same as the `+` operator for date.  |
| [addMonths](<data_flow_expressions_usage/_index.md>) | Add months to a date or time stamp. You can optionally pass a time zone.  |
| [between](<data_flow_expressions_usage/_index.md>) | Checks if the first value is in between two other values inclusively. You can compare numeric, string, and `datetime` values.  |
| [currentDate](<data_flow_expressions_usage/_index.md>) | Gets the current date when this job starts to run. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. The local time zone is used as the default. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true). |
| [currentTimestamp](<data_flow_expressions_usage/_index.md>) | Gets the current time stamp when the job starts to run with the local time zone.  |
| [currentUTC](<data_flow_expressions_usage/_index.md>) | Gets the current time stamp as UTC. If you want your current time to be interpreted in a different time zone than your cluster time zone, you can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. It defaults to the current time zone. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true). To convert the UTC time to a different time zone, use `fromUTC()`.  |
| [dayOfMonth](<data_flow_expressions_usage/_index.md>) | Gets the day of the month when given a date.  |
| [dayOfWeek](<data_flow_expressions_usage/_index.md>) | Gets the day of the week when given a date. For example, 1 is Sunday, 2 is Monday, and continues to 7, which is Saturday.  |
| [dayOfYear](<data_flow_expressions_usage/_index.md>) | Gets the day of the year when given a date.  |
| [days](<data_flow_expressions_usage/_index.md>) | Gives the duration in milliseconds for the number of days.  |
| [fromUTC](<data_flow_expressions_usage/_index.md>) | Converts to the time stamp from UTC. You can optionally pass the time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. It defaults to the current time zone. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true).  |
| [hour](<data_flow_expressions_usage/_index.md>) | Gets the hour value of a time stamp. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. The local time zone is used as the default. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true).  |
| [hours](<data_flow_expressions_usage/_index.md>) | Gives the duration in milliseconds for the number of hours.  |
| [isDate](<data_flow_expressions_usage/_index.md>) | Checks if the input date string is a date by using an optional input date format. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true). If the input date format is omitted, the default format is ``yyyy-[M]M-[d]d``. Accepted formats are ``[ yyyy, yyyy-[M]M, yyyy-[M]M-[d]d, yyyy-[M]M-[d]dT* ]``.|
| [isTimestamp](<data_flow_expressions_usage/_index.md>) | Checks if the input date string is a time stamp by using an optional input time stamp format. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true). If the time stamp is omitted, the default pattern ``yyyy-[M]M-[d]d hh:mm:ss[.f...]`` is used. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. The `Timestamp` function supports up to millisecond accuracy with a value of 999. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric&preserve-view=true#supported-format-elements).|
| [lastDayOfMonth](<data_flow_expressions_usage/_index.md>) | Gets the last date of the month when given a date.  |
| [millisecond](<data_flow_expressions_usage/_index.md>) | Gets the millisecond value of a date. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. The local time zone is used as the default. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true). |
| [milliseconds](<data_flow_expressions_usage/_index.md>) | Gives the duration in milliseconds for the number of milliseconds.  |
| [minus](<data_flow_expressions_usage/_index.md>) | Subtracts numbers. Subtracts the number of days from a date. Subtracts the duration from a time stamp. Subtracts two time stamps to get the difference in milliseconds. Same as the `-` operator.  |
| [minute](<data_flow_expressions_usage/_index.md>) | Gets the minute value of a time stamp. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. The local time zone is used as the default. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true).  |
| [minutes](<data_flow_expressions_usage/_index.md>) | Gives the duration in milliseconds for the number of minutes.  |
| [month](<data_flow_expressions_usage/_index.md>) | Gets the month value of a date or time stamp.  |
| [monthsBetween](<data_flow_expressions_usage/_index.md>) | Gets the number of months between two dates. You can round off the calculation. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. The local time zone is used as the default. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true).  |
| [second](<data_flow_expressions_usage/_index.md>) | Gets the second value of a date. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. The local time zone is used as the default. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true).  |
| [seconds](<data_flow_expressions_usage/_index.md>) | Gives the duration in milliseconds for the number of seconds.  |
| [subDays](<data_flow_expressions_usage/_index.md>) | Subtracts days from a date or time stamp. Same as the `-` operator for date.  |
| [subMonths](<data_flow_expressions_usage/_index.md>) | Subtracts months from a date or time stamp.  |
| [toDate](<data_flow_expressions_usage/_index.md>) | Converts an input date string to date by using an optional input date format. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true). If the input date format is omitted, the default format is `yyyy-[M]M-[d]d`. Accepted formats are `[ yyyy, yyyy-[M]M, yyyy-[M]M-[d]d, yyyy-[M]M-[d]dT* ]`.  |
| [toTimestamp](<data_flow_expressions_usage/_index.md>) | Converts a string to a time stamp when given an optional time stamp format. If the time stamp is omitted, the default pattern `yyyy-[M]M-[d]d hh:mm:ss[.f...]` is used. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. `Timestamp` supports up to millisecond accuracy with a value of 999. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true). |
| [toUTC](<data_flow_expressions_usage/_index.md>) | Converts the time stamp to UTC. You can pass an optional time zone in the form of `GMT`, `PST`, `UTC`, or `America/Cayman`. It defaults to the current time zone. Refer to [Kusto's format_datetime() function for available formats](https://learn.microsoft.com/en-us/kusto/query/format-datetime-function?view=microsoft-fabric#supported-format-elements&preserve-view=true).  |
| [weekOfYear](<data_flow_expressions_usage/_index.md>) | Gets the week of the year when given a date.  |
| [weeks](<data_flow_expressions_usage/_index.md>) | Gives the duration in milliseconds for the number of weeks.  |
| [year](<data_flow_expressions_usage/_index.md>) | Gets the year value of a date.  |
|||

## Related content

- [Aggregate functions](<data_flow_aggregate_functions.md>)
- [Array functions](<data_flow_array_functions.md>)
- [Cached lookup functions](<data_flow_cached_lookup_functions.md>)
- [Conversion functions](<data_flow_conversion_functions.md>)
- [Expression functions](<data_flow_expression_functions.md>)
- [Map functions](<data_flow_map_functions.md>)
- [Metafunctions](<data_flow_metafunctions.md>)
- [Window functions](<data_flow_window_functions.md>)
- [Usage details of all data transformation expressions](<data_flow_expressions_usage/_index.md>)
- [Learn how to use Expression Builder](<concepts_data_flow_expression_builder/_index.md>)
