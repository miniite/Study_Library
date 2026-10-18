---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views)

<!-- explainer:start -->
> **From Microsoft Learn** - Define and compute features using Databricks Feature Views with time-windowed aggregations, column selections, and request-time data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Feature Views enable you to define and compute features from data sources. Features can be defined using a variety of sources (Delta table, Kafka Stream, and request-time data) and computations (time-windowed aggregations, simple column selections, and more). This guide covers the following workflows:

- **Feature development** workflow
  - Use `create_feature` to define Unity Catalog feature objects that can be used in model training and serving workflows.
  - Alternatively, construct `Feature` objects locally and use `register_feature` to persist them to Unity Catalog later. Locally constructed features can be used with `create_training_set` before registration.
- **Model training** workflow
  - Use `create_training_set` to calculate point-in-time aggregated features for machine learning. For detailed documentation on training with Feature Views, see [Train models with Feature Views](<../train_with_declarative_features/_index.md>).
- **Feature materialization and serving** workflow
  - After defining a feature with `create_feature` or retrieving it using `get_feature`, you can use `materialize_features` to materialize the feature or set of features to an offline store for efficient reuse, or to an online store for online serving.
  - Use `create_training_set` with the materialized view to prepare an offline batch training dataset.

For API details, see [Feature Views API reference](<../feature_views_api_reference/_index.md>).

## Sections (read in order)

1. [Requirements + Quickstart example](<01_Requirements_Quickstart_example.md>)
2. [Streaming features](<02_Streaming_features.md>)
3. [Model training and inference](<03_Model_training_and_inference.md>)
4. [Best practices](<04_Best_practices.md>)
5. [Common patterns](<05_Common_patterns.md>)
6. [Limitations](<06_Limitations.md>)
