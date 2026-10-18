---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/function_reference/06_Date_timestamp_and_interval_functi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom calculation function reference - Date, timestamp, and interval functions

[← Cast functions](<05_Cast_functions.md>) · [String functions →](<07_String_functions.md>) · section 6/8 of [Custom calculation function reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Complete reference of supported functions for custom calculations in AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/function-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following functions to work with dates, timestamps, and intervals:

| Function | Description |
| --- | --- |
| [add\_months(start\_date, num\_months)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/add_months) | Returns the date that is `num_months` after `start_date`. |
| [curdate()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/curdate) | Returns the current date. |
| [current\_date()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_date) | Returns the current date. |
| [current\_timestamp()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_timestamp) | Returns the current timestamp. |
| [current\_timezone()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_timezone) | Returns the current session local timezone. |
| [date\_add(start\_date, num\_days)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date_add) | Returns the date that is `num_days` after `start_date`. |
| [date\_diff(endDate, startDate)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date_diff) | Returns the number of days from `startDate` to `endDate`. |
| [date\_format(expr, fmt)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date_format) | Converts a timestamp to a string in the format `fmt`. |
| [date\_part(field, source)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date_part) | Extracts a specific part, such as year, month, or day, from a date or timestamp. |
| [date\_sub(start\_date, num\_days)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date_sub) | Returns the date that is `num_days` before `start_date`. |
| [date\_trunc(fmt, source)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date_trunc) | Truncates a date or timestamp to a specified unit, such as year or month. |
| [dateadd(unit, value, expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/dateadd) | Adds the specified time interval to a date or timestamp. |
| [datediff(endDate, startDate)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/datediff) | Returns the number of days from `startDate` to `endDate`. |
| [day(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/day) | Returns the day of the month from the date or timestamp. |
| [dayname(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/dayname) | Returns the name of the day of the week from the date or timestamp. |
| [dayofmonth(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/dayofmonth) | Returns the day of the month from the date or timestamp. |
| [dayofweek(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/dayofweek) | Returns the day of the week from the date or timestamp (1 = Sunday, 7 = Saturday). |
| [dayofyear(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/dayofyear) | Returns the day of the year from the date or timestamp. |
| [extract(field FROM source)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/extract) | Extracts a part of the date or timestamp. |
| [from\_unixtime(unix\_time [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_unixtime) | Converts the number of seconds from Unix epoch to a timestamp. |
| [from\_utc\_timestamp(timestamp, timezone)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_utc_timestamp) | Interprets the given timestamp as UTC and converts to the given time zone. |
| [getdate()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/getdate) | Returns the current timestamp. |
| [hour(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/hour) | Returns the hour component of the timestamp. |
| [last\_day(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/last_day) | Returns the last day of the month which the date or timestamp belongs to. |
| [make\_date(year, month, day)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/make_date) | Creates a date from year, month, and day fields. |
| [make\_timestamp(year, month, day, hour, min, sec [, timezone])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/make_timestamp) | Creates a timestamp from year, month, day, hour, minute, second, and optionally timezone fields. |
| [minute(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/minute) | Returns the minute component of the timestamp. |
| [month(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/month) | Returns the month component of the date or timestamp. |
| [months\_between(timestamp1, timestamp2 [, roundOff])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/months_between) | Returns the number of months between `timestamp1` and `timestamp2`. |
| [next\_day(start\_date, day\_of\_week)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/next_day) | Returns the first date which is later than `start_date` and named as `day_of_week`. |
| [now()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/now) | Returns the current timestamp. |
| [quarter(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/quarter) | Returns the quarter of the year for the date or timestamp (1 to 4). |
| [second(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/second) | Returns the second component of the timestamp. |
| [timediff(endDate, startDate)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timediff) | Returns the difference between two timestamps measured in units. |
| [timestamp\_micros(microseconds)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestamp_micros) | Creates a timestamp from the number of microseconds since Unix epoch. |
| [timestamp\_millis(milliseconds)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestamp_millis) | Creates a timestamp from the number of milliseconds since Unix epoch. |
| [timestamp\_seconds(seconds)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestamp_seconds) | Creates a timestamp from the number of seconds since Unix epoch. |
| [timestampadd(unit, value, timestamp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestampadd) | Adds the specified time interval to a timestamp. |
| [timestampdiff(unit, start, end)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/timestampdiff) | Returns the difference between two timestamps measured in units. |
| [to\_date(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_date) | Converts the `expr` with the `fmt` to a date. |
| [to\_timestamp(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_timestamp) | Converts the `expr` with the `fmt` to a timestamp. |
| [to\_unix\_timestamp(expr [, fmt])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_unix_timestamp) | Returns the Unix timestamp of the given time. |
| [to\_utc\_timestamp(timestamp, timezone)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_utc_timestamp) | Interprets the given timestamp in the given time zone and converts to UTC. |
| [trunc(expr, fmt)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/trunc) | Returns `expr` with the time portion of the day truncated to the unit specified by the format model `fmt`. |
| [unix\_micros(timestamp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_micros) | Returns the number of microseconds since Unix epoch. |
| [unix\_millis(timestamp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_millis) | Returns the number of milliseconds since Unix epoch. |
| [unix\_seconds(timestamp)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_seconds) | Returns the number of seconds since Unix epoch. |
| [unix\_timestamp([expr [, fmt]])](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/unix_timestamp) | Returns the Unix timestamp of the given time. |
| [weekday(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/weekday) | Returns the day of the week from the date or timestamp (0 = Monday, 6 = Sunday). |
| [weekofyear(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/weekofyear) | Returns the week of the year from the date or timestamp. |
| [year(expr)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/year) | Returns the year component of the date or timestamp. |
