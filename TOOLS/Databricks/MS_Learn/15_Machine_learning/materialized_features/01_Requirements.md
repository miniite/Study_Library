---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views - Requirements

[← overview](<_index.md>) · [ColumnSelection materialization →](<02_ColumnSelection_materialization.md>) · section 1/8 of [Materialize Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Features must be created as Feature Views and stored in Unity Catalog.
- For version requirements, see [Requirements](<../feature_views/01_Requirements_Quickstart_example.md#requirements>).

## Materialization support by feature type

Whether and where a feature can be materialized depends on its type:

- `ColumnSelection` features can be materialized to online stores. See [ColumnSelection materialization](#columnselection-materialization).
- Batch `Last` features with a `RollingWindow` can be materialized to online stores. See [Materialize freshness-bounded latest values](#last-rolling-window-materialization).
- `RequestSource`, `FeatureViewSource`, and `CustomUDF` features cannot be materialized. See [On-demand features and materialization](#on-demand-materialization).

Features that materialize only to online stores are still usable offline: `create_training_set` and `compute_features` compute their point-in-time values directly from the source, so no offline materialization is needed.
