---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/10_Materialization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Materialization

[← Window measures](<09_Window_measures.md>) · [Formatting examples →](<11_Formatting_examples.md>) · section 10/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `materialization` field configures automatic query acceleration using materialized views. For detailed information about how materialization works, requirements, and best practices, see [Materialization for metric views](<../materialization/_index.md>).

Note

You can't materialize a metric view that defines parameters.

The `materialization` field includes the following top-level fields:

| Field | Type | Description |
| --- | --- | --- |
| `schedule` | String | Optional. Refresh schedule. Uses the same syntax as the [schedule clause on materialized views](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view#syntax). If omitted, materializations are refreshed only manually. To trigger a manual refresh, see [Manual refresh](<../materialization/07_Materialization_lifecycle.md#manual-refresh>). The `TRIGGER ON UPDATE` clause is not supported. |
| `mode` | String | Required. Must be set to `relaxed`. |
| `materialized_views` | Array | Required. List of materialized views to materialize. Each entry requires the fields described below. |

Each entry in `materialized_views` includes the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Required. The name of the materialization. |
| `type` | String | Required. Type of materialization. Supported values: `aggregated` (requires `dimensions`, `measures`, or both) or `unaggregated`. Only one `unaggregated` entry is allowed per metric view. Unaggregated entries don't use the `dimensions` or `measures` fields. |
| `dimensions` | Array | Conditional. List of field names to materialize, using the `dimensions` keyword even if your top-level definition uses `fields`. Required if `type` is `aggregated` and no `measures` are specified. |
| `measures` | Array | Conditional. List of measure names to materialize. Required if `type` is `aggregated` and no `dimensions` are specified. |
| `cluster_by` | Object | Optional. Clustering columns for the materialization, equivalent to the [`CLUSTER BY` clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view) on a materialized view. Specify `cols` with a list of column names, or set `auto: true` to let Databricks choose the clustering columns automatically. |
| `partition_by` | Array | Optional. List of columns to partition the materialization by, equivalent to the [`PARTITION BY` clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view) on a materialized view. |

Note

The materialization block uses the `dimensions:` keyword rather than `fields:`. Use `dimensions:` when listing fields to materialize, even if your top-level definition uses `fields:`.

### Materialization example

The following example defines a metric view with multiple materializations:

```yaml
version: 1.1
source: prod.operations.orders_enriched_view
filter: revenue > 0
# filter, fields, and measures can't use invoker-dependent expressions: no current_user(), is_member(), etc.
# source can't have RLS, column masking, or ABAC policies

joins:
  - name: customers
    source: prod.operations.customers
    on: source.customer_id = customers.id
    # if one-to-many, all materializations below drop to exact match only

fields:
  - name: category
    expr: substring(category, 5)
  - name: order_date
    expr: order_date

measures:
  - name: total_revenue
    expr: SUM(revenue)

  - name: number_of_suppliers
    expr: COUNT(DISTINCT supplier_id)

  - name: revenue_for_open_orders
    expr: SUM(revenue) FILTER (WHERE status = 'O')

  - name: blended_margin
    expr: SUM(revenue) - SUM(cost)

  - name: rolling_7day_customers
    expr: COUNT(DISTINCT customer_id)
    window:
      - order: order_date
        range: trailing 7 day
        semiadditive: last

materialization:
  schedule: every 6 hours
  mode: relaxed

  materialized_views:
    - name: baseline
      type: unaggregated
      # only one allowed per metric view; doesn't use dimensions or measures keys
      # no benefit if source is an unfiltered direct table reference

    - name: daily_status_metrics
      type: aggregated
      dimensions:
        - order_date
        - category # avoid overly granular dimensions, such as millisecond timestamps
      measures:
        - total_revenue # rollup-eligible
        - number_of_suppliers # exact match only (non-additive)
        - revenue_for_open_orders # rollup-eligible (deterministic filter)
        - blended_margin # exact match only (multiple aggregates)
        - rolling_7day_customers # exact match only (window measure)
      cluster_by:
        cols:
          - order_date
          - category
      partition_by:
        - order_date
```

## Column name references

When referencing column names that contain spaces or special characters in YAML expressions, enclose the column name in backticks. If the expression starts with a backtick and is used directly as a YAML value, wrap the entire expression in double quotes. Valid YAML values cannot start with a backtick.
