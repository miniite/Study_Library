---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization/03_Configuration_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views - Configuration reference

[← Requirements](<02_Requirements.md>) · [Query rewrite mode →](<04_Query_rewrite_mode.md>) · section 3/7 of [Materialization for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You configure materialization in a top-level `materialization` field in the metric view YAML definition. This field sets the query rewrite `mode` (always `relaxed`), an optional refresh `schedule`, and a list of `materialized_views` to maintain. Each materialized view is either `aggregated`, which pre-computes specific dimensions and measures, or `unaggregated`, which materializes the full data model.

For the complete field-by-field specification, including required and optional fields, allowed values, and the `schedule` clause restrictions, see [Materialization](<../yaml_reference/10_Materialization.md#materialization>).

### Example definition

The following example defines a metric view with one unaggregated and two aggregated materializations:

```yaml
version: 1.1

source: prod.operations.orders_enriched_view

filter: revenue > 0

fields:
  - name: category
    expr: substring(category, 5)

  - name: color
    expr: color

measures:
  - name: total_revenue
    expr: SUM(revenue)

  - name: number_of_suppliers
    expr: COUNT(DISTINCT supplier_id)

materialization:
  schedule: every 6 hours
  mode: relaxed

  materialized_views:
    - name: baseline
      type: unaggregated

    - name: revenue_breakdown
      type: aggregated
      dimensions:
        - category
        - color
      measures:
        - total_revenue
      cluster_by:
        cols:
          - category
          - color
      partition_by:
        - category

    - name: suppliers_by_category
      type: aggregated
      dimensions:
        - category
      measures:
        - number_of_suppliers
```

Note

The `materialization` block uses the `dimensions:` keyword to list fields to materialize, even though the top-level definition uses `fields:`. The two keywords are equivalent. See [Fields](<../yaml_reference/05_Fields.md#fields>).

The `revenue_breakdown` materialization uses `cluster_by` and `partition_by` to control how the materialized data is physically laid out, the same way as the `CLUSTER BY` and `PARTITION BY` clauses on a materialized view. For the complete field specification, see [Materialization](<../yaml_reference/10_Materialization.md#materialization>).

Create the metric view using SQL

To create this metric view outside Catalog Explorer, wrap the YAML in `CREATE OR REPLACE VIEW ... WITH METRICS LANGUAGE YAML AS` and place the definition between the `$$` delimiters:

```sql
CREATE OR REPLACE VIEW catalog.schema.orders_materialized WITH METRICS LANGUAGE YAML AS
$$
  version: 1.1

  source: prod.operations.orders_enriched_view

  filter: revenue > 0

  dimensions:
    - name: category
      expr: substring(category, 5)

    - name: color
      expr: color

  measures:
    - name: total_revenue
      expr: SUM(revenue)

    - name: number_of_suppliers
      expr: COUNT(DISTINCT supplier_id)

  materialization:
    schedule: every 6 hours
    mode: relaxed

    materialized_views:
      - name: baseline
        type: unaggregated

      - name: revenue_breakdown
        type: aggregated
        dimensions:
          - category
          - color
        measures:
          - total_revenue

      - name: suppliers_by_category
        type: aggregated
        dimensions:
          - category
        measures:
          - number_of_suppliers
$$
```
