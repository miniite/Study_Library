---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views/03_Model_training_and_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views - Model training and inference

[← Streaming features](<02_Streaming_features.md>) · [Best practices →](<04_Best_practices.md>) · section 3/6 of [Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Define and compute features using Databricks Feature Views with time-windowed aggregations, column selections, and request-time data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To train models and run batch inference with Feature Views, including `log_model()`, `score_batch()`, and `create_training_set()`, see [Train models with Feature Views](<../train_with_declarative_features/_index.md>).

## Feature materialization

After you define features, you can materialize them to offline or online stores for efficient reuse in training and serving workflows. For features backed by a Delta table source, Databricks uses [change data feed](<../../21_Tables/change_data_feed/_index.md>) (CDF) to incrementally process source data, keeping ongoing materialization efficient. After materializing features, you can serve models using CPU model serving. For details, see [Materialize Feature Views](<../materialized_features/_index.md>).
