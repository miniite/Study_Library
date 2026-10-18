---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features/04_On_demand_features_and_materializa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views - On-demand features and materialization

[← Materialize freshness-bounded latest values](<03_Materialize_freshness_bounded_late.md>) · [Permissions →](<05_Permissions.md>) · section 4/8 of [Materialize Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`RequestSource` values come from the training DataFrame or inference request, so there is no source table to materialize. `FeatureViewSource` features apply a `CustomUDF` to upstream feature values during training or serving. They do not store a precomputed result. Materialization is also unsupported for `CustomUDF` features backed by a Delta table.

For a dependency graph such as `revenue_sum_7d` and `cost_sum_7d` feeding a `margin` feature:

- For offline training, call `create_training_set` with `margin`. It resolves the upstream features and computes point-in-time values, using compatible offline materializations when available.
- For online serving, materialize the supported revenue and cost features to an online store. The endpoint looks them up and computes `margin` for each request.
- Pass only the supported upstream features to `materialize_features`, not `margin` or any request-backed features. Materialization does not recursively materialize a derived feature's dependencies.

A graph that uses only request-backed features does not need an online store. See [Train with FeatureViewSource features](<../train_with_declarative_features/_index.md>) and [Serve derived features](<../serve_declarative_features/_index.md>).
