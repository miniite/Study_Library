---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filter_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filter-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard filter types

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filter-types)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure AI/BI dashboard filters: multiple values, single value, date picker, date range, text entry, and range slider, on fields or parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filter-types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filter-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI/BI dashboard filters let viewers interact with a dashboard and dynamically adjust the data displayed. You can configure six filter types, multiple values, single value, date picker, date range, text entry, and range slider, on fields or parameters across one or more datasets.

## Filter widgets

Anyone with CAN EDIT permissions or above can add filters to a draft dashboard canvas. Filter widgets allow dashboard viewers to interact with dashboard data. After you create a filter, you can configure it to filter on a particular field or correspond to a defined parameter. A single filter widget can be applied to:

- Fields in one or more datasets
- Parameters in one or more datasets
- A combination of fields and parameters to generate a query-based drop-down list. See [Work with dashboard parameters](<parameters/_index.md>) and [Use query-based parameters](<query_based_params.md>).

## Filter types

When a filter widget is selected on the dashboard, a configuration panel appears on the right. You can use this panel to choose the filter type, decide whether to include a title or description and specify the data to be filtered. You can apply filters to one or more datasets. The following examples show the types of filters you can use and the configuration settings for each filter.

![Connect filter to datasets in configuration panel](<../_media/filter_connect_data_bda1c5_a8f345.gif>)

See [AI/BI dashboard visualization types](<types/_index.md>) for an explanation of visualization configuration settings.

### Multiple values

A multiple value filter creates a drop-down list of all possible values in a field. Dashboard viewers can select one or more filter values to include or exclude from the data presented in the visualization. When the viewer makes a filter selection, the chart updates with filtered values.

The drop-down stays open between selections, so viewers keep their place in the list while choosing multiple values. Viewers can also type in the drop-down to narrow the list, then select **Select all matching** to select every matching value at once. Selections are additive across searches, so viewers can narrow the list, select all results, clear the search, and repeat to keep adding values.

![A point map visualization showing average number of bedrooms by price. A filter with multiple values selected excludes selected values from the chart.](<../_media/filter_multi_value_b426f2_48efff.png>)

**Configuration details**:

- Filter type: **Multiple values**
- Title: Clerk ID
- Fields: **orders.o\_clerk**

### Single value

A single value filter creates a drop-down list of all possible values in a field. Dashboard viewers can choose a filter value to apply to a visualization. The chart changes dynamically when the viewer selects a new value.

![An area visualization showing total price and order year in a chart. A single-value filter controls which data appear on the chart.](<../_media/filter_single_value_15beda_42030a.png>)

**Configuration details**:

- Filter type: **Single value**
- Title: **Clerk ID**
- Fields: **orders.o\_clerk**
- Settings: **Allow *All***

For single-value filters, **Allow *All*** automatically inserts **All** as an option in the drop-down, allowing viewers to filter for all data.

### Date picker

A date picker filter allows dashboard viewers to focus dashboard widgets on a single day. They can type a date into the widget or select one from the calendar drop-down.

When setting parameters with a **Date Picker** filter, dates that appear in the underlying query's results are shown in black. Dates that do not appear in the query results are gray. Users can choose gray dates even though they are not included in the underlying query.

![A counter visualization showing total revenue by day compared to target number. A date-picker filter controls which data is included in the calculation.](<../_media/filter_date_picker_d7d37d_2b9e0d.png>)

**Configuration details**:

- Filter type: **Date picker**
- Title: **Select date**
- Fields: **orders.o\_orderdate**

**Relative date syntax**: When the date picker is in relative mode, viewers can enter a relative date expression, such as `now-7d`, directly into the input. For the full grammar and the list of unit letters, see [Relative date syntax](#relative-date-syntax).

### Date range picker

A date range filter allows dashboard viewers to quickly select a date range, such as the last 24 hours or the last two weeks. Alternatively, you can select a custom date range by typing in a date or choosing a start point and end point from the calendar.

![A line chart visualization showing total sales per month. A date-range filter controls the start date and end date of the displayed data.](<../_media/filter_date_range_f70e03_0043f3.png>)

**Configuration details**:

- Filter type: **Date range picker**
- Title: **Date range**
- Fields: **customers and orders.o\_orderdate**

#### Relative date syntax

When the date range picker is in relative mode, viewers can enter a relative date expression directly in the start or end input instead of selecting a preset or calendar date. The expression is re-evaluated every time the dashboard runs, so the range always stays current.

An expression is built from up to three parts, in this order:

- **Anchor**: Every expression begins with `now`, which represents the current date and time. Use `now` on its own to mean the present moment.
- **Offsets**: After `now`, add zero or more offsets to move backward or forward in time. Each offset is a sign (`+` or `-`), a whole number, and a unit letter, such as `-7d` or `+1M`. Both the sign and the number are required, so write `now-1d`, not `now-d`, and decimals are not supported. To combine offsets, chain them with no spaces, such as `now-1y-3M` for one year and three months ago. Offsets are applied from left to right.
- **Rounding**: To snap the result to a unit boundary, end the expression with `/` and a unit letter, such as `now/d` or `now-1M/M`. Rounding is applied after all offsets. The direction depends on which input holds the expression. In the **start** input, the value rounds down to the beginning of the unit. In the **end** input, it rounds up to the end of the unit. For example, `now/d` is midnight this morning in the start input and the last moment of today in the end input. Rounding by week (`/w`) rounds to Monday.

Don't add spaces anywhere in an expression. The following table shows common expressions. Expressions that use rounding are shown as they evaluate in the start input:

| Expression | Result |
| --- | --- |
| `now` | The current date and time. |
| `now-1h` | One hour ago. |
| `now-7d` | Seven days ago. |
| `now/d` | Midnight this morning (the start of the current day). |
| `now-1M/M` | The start of last month (subtract one month, then round to the month). |
| `now-1y-3M` | One year and three months ago. Chain offsets to combine them. |
| `now+2d/d` | The start of the day two days from now. |

Unit letters are case-sensitive, and the same letters apply to both offsets and rounding. For example, `M` is month and `m` is minute:

| Letter | Unit |
| --- | --- |
| `y` | Year |
| `M` | Month |
| `w` | Week |
| `d` | Day |
| `h` | Hour |
| `m` | Minute |
| `s` | Second |

An expression is invalid in the following cases. When the input is invalid, the picker keeps the previous selection.

| Invalid example | Why |
| --- | --- |
| `now-30x` | `x` isn't a recognized unit letter. |
| `now-d` | The offset is missing its number. |
| `now-` | The expression is incomplete. |

### Text entry

A text entry filter allows dashboard viewers to type an entry into a filter widget and return records that match. In the configuration panel, set the match mode to one of the following:

- **Contains**: Returns records where the field contains the search text anywhere in the string.
- **Exact match**: Returns records where the field value exactly equals the search text.
- **Starts with**: Returns records where the field value begins with the search text.

You can also check **Case sensitive** to make the search case-sensitive.

![A table visualization showing customer comments is filtered by a widget configured for text entry.](<../_media/filter_text_entry_4ebf87_815993.png>)

**Configuration details**:

- Filter type: **Text entry**
- Title: **Keyword**
- Fields: **orders.o\_comment**
- Match mode: **Contains**

### Range slider

A range slider allows dashboard viewers to select a numeric range as a filter. When they use the slider to adjust the values, any visualizations associated with that dataset automatically update.

![A bar chart showing customer account balances by marketing segment with a range slider filter that controls the range of values in the chart. ](<../_media/filter_range_slider_af42d8_a707f2.png>)

**Configuration details**:

- Filter type: **Range slider**
- Title: **Balance**
- Fields: **customers.c\_acctbal**
