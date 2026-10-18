---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_store/01_Conceptual_overview_Choose_an_auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Feature Store - Conceptual overview + Choose an authoring strategy

[← overview](<_index.md>) · [Tutorials →](<02_Tutorials.md>) · section 1/3 of [Databricks Feature Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Databricks Feature Store is a central registry for ML features in Unity Catalog, providing governance, lineage, point-in-time joins, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Conceptual overview

For an overview of how Databricks Feature Store works and a glossary of terms, see [Databricks Feature Store overview and glossary](<../concepts_4edb7e.md>).

Feature Store supports two ways to author features. Both create Unity Catalog-governed features and both can publish to the Online Feature Store. In general, Feature Views are recommended for most new cases, although feature tables are the best fit for flexible, multi-stage batch workloads.

| Strategy | Best for | How it works |
| --- | --- | --- |
| **Feature Views** (recommended) | Most new projects, time-windowed aggregations, and streaming features. | Define features declaratively as Unity Catalog `Feature` objects. Databricks creates and manages the feature pipelines. You can experiment on locally defined features in a notebook before registering them, and materialize feature pipelines. Stream Feature Views support sub-second fresh feature data with direct writes from [Real-time mode](<../../22_Apache_Spark/concepts_8cc60e.md>) to the [Online Feature Store](<../online_feature_store/_index.md>). |
| **Feature tables** | Features you compute using Lakeflow or Spark Declarative Pipelines, and workloads that need Delta Sharing, a third-party online store, or a generally available (GA)-only authoring path. | Write feature values to a Delta table in Unity Catalog that has a primary key. You own the pipeline that populates and refreshes the table. |

## Develop features

| Feature | Description |
| --- | --- |
| [Feature Views](<../feature_views/_index.md>) | Define and compute features declaratively using Feature Views, including time-windowed aggregations and streaming features. |
| [Materialize Feature Views](<../materialized_features/_index.md>) | Materialize Feature Views for offline training or online serving. |
| [Purge feature values for entities](<../purge_feature_entities.md>) | Remove materialized feature values for selected entities from offline and online stores. |
| [Feature tables in Unity Catalog](<../feature_tables_uc/_index.md>) | Create and work with feature tables. |

## Discover and share features

| Feature | Description |
| --- | --- |
| [Explore feature tables in Unity Catalog](<../ui_uc.md>) | Explore and manage feature tables using Catalog Explorer and the Features UI. |
| [Use tags with feature tables and features in Unity Catalog](<../feature_tables_uc/07_Use_tags_with_feature_tables_and_f.md#use-tags-with-feature-tables-and-features-in-unity-catalog>) | Use simple key-value pairs to categorize and manage your feature tables and features. |
| [Explore Feature Views in Unity Catalog](<../explore_feature_views.md>) | Browse Feature View definitions and materialization status in the Databricks UI. |

## Use features in training workflows

| Feature | Description |
| --- | --- |
| [Train models with feature tables](<../train_models_with_feature_store/_index.md>) | Use features to train models. |
| [Point-in-time feature joins](<../time_series/_index.md>) | Use point-in-time correctness to create a training dataset that reflects feature values as of the time a label observation was recorded. |
| [Feature Engineering Python API](<../python_api.md>) | Python API reference |

## Serve features

| Feature | Description |
| --- | --- |
| [Databricks Online Feature Stores](<../online_feature_store/_index.md>) | Serve feature data to online applications and real-time machine learning models. Powered by Databricks Lakebase. |
| [Model Serving with automatic feature lookup](<../automatic_feature_lookup.md>) | Automatically look up feature values from an online store. |
| [Serve feature tables](<../feature_function_serving/_index.md>) | Serve features to models and applications outside of Databricks. |
| [On-demand feature computation](<../on_demand_features/_index.md>) | Calculate feature values at the time of inference. |

## Feature governance and lineage

| Feature | Description |
| --- | --- |
| [Feature governance and lineage](<../lineage.md>) | Use Unity Catalog to control access to feature tables and view the lineage of a feature table, model, or function. |
