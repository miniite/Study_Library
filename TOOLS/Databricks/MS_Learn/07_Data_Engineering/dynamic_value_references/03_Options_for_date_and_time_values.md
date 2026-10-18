---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dynamic_value_references/03_Options_for_date_and_time_values"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic value references - Options for date and time values

[← Supported value references](<02_Supported_value_references.md>) · [SQL output options →](<04_SQL_output_options.md>) · section 3/5 of [Dynamic value references](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use dynamic value references in Lakeflow Jobs to pass job run context, such as the job ID, run ID, start time, parameters, and task state, into a job's tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references](https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following arguments to specify the return value from time-based parameter variables. All return values are based on a timestamp in the UTC timezone.

| Argument | Description |
| --- | --- |
| `iso_weekday` | Returns a digit from 1 to 7, representing the day of the week of the timestamp. |
| `is_weekday` | Returns `true` if the timestamp is on a weekday. |
| `iso_date` | Returns the date in ISO format. |
| `iso_datetime` | Returns the date and time in ISO format. |
| `year` | Returns the year part of the timestamp. |
| `month` | Returns the month part of the timestamp. |
| `day` | Returns the day part of the timestamp. |
| `hour` | Returns the hour part of the timestamp. |
| `minute` | Returns the minute part of the timestamp. |
| `second` | Returns the second part of the timestamp. |
| `timestamp_ms` | Returns the timestamp in milliseconds. |
