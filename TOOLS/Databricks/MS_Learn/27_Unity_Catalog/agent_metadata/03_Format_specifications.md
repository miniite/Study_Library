---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/agent_metadata/03_Format_specifications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent metadata in metric views - Format specifications

[← Synonyms](<02_Synonyms.md>) · [Complete example →](<04_Complete_example.md>) · section 3/4 of [Agent metadata in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use semantic metadata in metric views to enhance data visualization and improve LLM accuracy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Format specifications define how values should be displayed in visualization tools. The following tables include supported format types and examples.

### Numeric formats

| Format Type | Required Options | Optional Options |
| --- | --- | --- |
| **Number**: Use plain number format for general numeric values with optional decimal place control and abbreviation options. | `type: number` | - `decimal_places`: Controls the number of places shown after the decimal.   - `type`: (Required if `decimal_places` is specified)     - `max`     - `exact`     - `all`   - `places`: Integer value from 0-10 (required if type is `max` or `exact`) - `hide_group_separator`: When set to true, removes any applicable number grouping separator, such as a `,`.   - `true`   - `false` - `abbreviation`:   - `none`   - `compact`   - `scientific` |
| **Currency**: Use currency format for monetary values with ISO-4217 currency codes. | `type: currency` | - `currency_code`: ISO-4217 code (required). For example, the following codes insert the symbol for US dollars, Euros, and Yen, respectively.   - `USD`   - `EUR`   - `JPY` - `decimal_places`: Controls the number of places shown after the decimal.   - `type`: (Required if `decimal_places` is specified)     - `max`     - `exact`     - `all` - `hide_group_separator`: When set to true, removes any applicable number grouping separator.   - `true`   - `false` - `abbreviation`:   - `none`   - `compact`   - `scientific` |
| **Percentage**: Use percentage format for ratio values expressed as percentages. | `type: percentage` | - `decimal_places`: Controls the number of places shown after the decimal.   - `type`: (Required if `decimal_places` is specified)     - `max`     - `exact`     - `all` - `hide_group_separator`: When set to true, removes any applicable number grouping separator.   - `true`   - `false` |
| **Byte**: Use byte format for data size values displayed with appropriate byte units (KB, MB, GB, etc.). | `type: byte` | - `decimal_places`: Controls the number of places shown after the decimal.   - `type`: (Required if `decimal_places` is specified)     - `max`     - `exact`     - `all`   - `places`: Integer value from 0-10 (required if type is `max` or `exact`) - `hide_group_separator`: When set to true, removes any applicable number grouping separator.   - `true`   - `false` |

### Numeric formatting examples

#### Number

```yaml
format:
  type: number
  decimal_places:
    type: max
    places: 2
  hide_group_separator: false
  abbreviation: compact
```

#### Currency

```yaml
format:
  type: currency
  currency_code: USD
  decimal_places:
    type: exact
    places: 2
  hide_group_separator: false
  abbreviation: compact
```

#### Percentage

```yaml
format:
  type: percentage
  decimal_places:
    type: all
  hide_group_separator: true
```

#### Byte

```yaml
format:
  type: byte
  decimal_places:
    type: max
    places: 2
  hide_group_separator: false
```

### Date and time formats

The following table explains how to work with date and time formats.

| Format Type | Required Options | Optional Options |
| --- | --- | --- |
| **Date**: Use date format for date values with various display options. | - `type: date` - `date_format`: Controls the way the date is displayed   - `locale_short_month`: Displays the date with an abbreviated month   - `locale_long_month`: Displays the date with the full name of the month   - `year_month_day`: Formats the date as YYYY-MM-DD   - `locale_number_month`: Displays the date with a month as a number   - `year_week`: Formats the date as a year and a week number. For example, `2025-W1` | - `leading_zeros`: Controls whether single digit numbers are preceded by a zero - `true` - `false` |
| **DateTime**: Use datetime format for timestamp values combining date and time. | - `type: date_time` - `date_format`: Controls the way the date is displayed   - `no_date`: Date is hidden   - `locale_short_month`: Displays the date with an abbreviated month   - `locale_long_month`: Displays the date with the full name of the month   - `year_month_day`: Formats the date as YYYY-MM-DD   - `locale_number_month`: Displays the date with a month as a number   - `year_week`: Formats the date as a year and a week number. For example, `2025-W1` - `time_format`:   - `no_time`: Time is hidden   - `locale_hour_minute`: Displays the hour and minute   - `locale_hour_minute_second`: Displays the hour, minute, and second | - `leading_zeros`: Controls whether single digit numbers are preceded by a zero   - `true`   - `false` |

Note

When working with a `date_time` type, at least one of `date_format` or `time_format` must specify a value other than `no_date` or `no_time`.

### Datetime formatting examples

#### Date

```yaml
format:
  type: date
  date_format: year_month_day
  leading_zeros: true
```

#### DateTime

```yaml
format:
  type: date_time
  date_format: year_month_day
  time_format: locale_hour_minute_second
  leading_zeros: false
```

## Downstream tools integration

Semantic metadata automatically populates downstream tools that consume the metric view:

- **AI/BI dashboards**: Display names and format specifications are automatically populated in dashboard datasets and visualizations to improve dashboard readability.
- **Genie Agents**: Synonyms are automatically imported to help Genie better discover and understand available fields and measures from the metric view.
