---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/09_Window_measures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Window measures

[← Bulk-import fields and measures with wildcards](<08_Bulk_import_fields_and_measures_wi.md>) · [Materialization →](<10_Materialization.md>) · section 9/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `window` field defines windowed, cumulative, or semiadditive aggregations for measures. For detailed information about window measures and use cases, see [Window measures](<../advanced_techniques/01_Window_measures.md#window-measures>).

Each window specification includes the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `order` | String | Required. The field that determines the ordering of the window. [(1)](#window-order-footnote) |
| `range` | String | Required. The extent of the window. See [Supported `range` values](#supported-range-values). The numeric value in a `trailing` or `leading` range can be an integer parameter instead of a literal, so a caller passes the window size in at query time. See [Pass a window size as a parameter](#window-parameters). |
| `semiadditive` | String | Required. Aggregation method. Supported values: `first` or `last`. |
| `offset` | String or integer | Optional. Requires YAML specification version 1.1 or above. Shifts the window frame backward or forward along the `order` field by a fixed amount. A negative value looks backward and a positive value looks forward. `offset` supports two forms. A **dated offset** has the form `<n> <period>`, where `period` is one of `day`, `days`, `month`, `months`, `year`, or `years`, for example `-12 month` or `1 year`. A dated offset requires the `order` field to be a date or timestamp column and requires Databricks Runtime 18.1 or above. A **numeric offset** is a unitless signed integer, such as `-1` or `3`, that steps the frame by that many positions along a consecutive integer `order` column. A numeric offset requires Databricks Runtime 19 or above. `offset` has no effect on `range: all`. If the shifted frame falls outside the available data, the measure evaluates to `NULL`. The signed integer can be an integer parameter instead of a literal, so a caller passes the offset in at query time. The sign must be part of the parameter's value, not written before the parameter name. See [Pass a window size as a parameter](#window-parameters). For dated examples, see [How `offset` shifts the window frame](<../advanced_techniques/_index.md>). For numeric-index examples, see [Window measures on a numeric index column](<../advanced_techniques/_index.md>). |

**(1)** The referenced field must be deterministic. Non-deterministic expressions such as `rand()`, `uuid()`, or `current_timestamp()` produce unpredictable window ordering and can lead to incorrect aggregation results.

### Supported `range` values

- `current`: Rows where the window ordering value equals the anchor row's value.
- `cumulative`: All rows where the window ordering value is less than or equal to the anchor row's value.
- `trailing <value> [<unit>] [inclusive | exclusive]`: Rows from the anchor row going backward by the specified amount, for example `trailing 7 day`. The optional `inclusive` or `exclusive` modifier requires Databricks Runtime 18.1 and YAML specification version 1.1 or above, and controls whether the anchor row is included in the window. The default is `exclusive`. See [Include or exclude the anchor row](<../advanced_techniques/_index.md>).
- `leading <value> [<unit>] [inclusive | exclusive]`: Rows from the anchor row going forward by the specified amount, for example `leading 3 month`. The optional `inclusive` or `exclusive` modifier requires Databricks Runtime 18.1 and YAML specification version 1.1 or above, and controls whether the anchor row is included in the window. The default is `exclusive`. See [Include or exclude the anchor row](<../advanced_techniques/_index.md>).
- `all`: All rows regardless of the window ordering value.

`<unit>` is one of `day`, `days`, `month`, `months`, `year`, or `years`, and requires the `order` field to be a date or timestamp column. Omit `<unit>` to write a **unitless range** such as `trailing 3` or `leading 2`, which steps by that many positions along a consecutive integer `order` column instead of by a time unit. A unitless range requires Databricks Runtime 19 or above. See [Window measures on a numeric index column](<../advanced_techniques/_index.md>).

### Window measure example

The following example calculates a rolling 7-day count of unique customers:

```yaml
version: 1.1
source: samples.tpch.orders

fields:
  - name: order_date
    expr: o_orderdate

measures:
  - name: rolling_7day_customers
    expr: COUNT(DISTINCT o_custkey)
    display_name: '7-Day Rolling Customers'
    window:
      - order: order_date
        range: trailing 7 day
        semiadditive: last
```

### Pass a window size as a parameter

Instead of hardcoding the numeric value in a `trailing` or `leading` `range` or in an `offset`, you can reference a [parameter](#parameters), so a caller passes the window size in when they query the metric view. This requires a SQL warehouse or other compute resource running Databricks Runtime 18.2 or above.

The following rules apply to a parameter used as a window size:

- The parameter's `data_type` must be integral, such as `int`, `smallint`, or `bigint`.
- The value must be a bare parameter name, not an expression. For example, use `trailing window_size day`, not `trailing window_size + 1 day`. You also can't write a sign before the parameter name, such as `-window_size` in an `offset`. To pass a negative offset, put the sign inside the parameter's value.
- The parameter can't be named after a window keyword, such as a range type (`trailing`, `leading`), a period (`day`, `month`, `year`), an inclusivity keyword (`inclusive`, `exclusive`), or `offset`.
- The unit stays literal. You can parameterize only the numeric magnitude, not the period.

The following example defines a `window_size` parameter and references it in a `trailing` range, so each caller chooses the number of days in the rolling window:

```yaml
version: 1.1
source: samples.tpch.orders

parameters:
  - name: window_size
    data_type: int
    default: 7

fields:
  - name: order_date
    expr: o_orderdate

measures:
  - name: rolling_customers
    expr: COUNT(DISTINCT o_custkey)
    display_name: 'Rolling Customers'
    window:
      - order: order_date
        range: trailing window_size day
        semiadditive: last
```

To query a metric view that defines parameters, see [Query a metric view with parameters](<../use_parameters.md#query-parameterized>).
