---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_store"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Feature Store

**Learn page, split into 3 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks Feature Store is a central registry for ML features in Unity Catalog, providing governance, lineage, point-in-time joins, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Feature Store is a central registry for the features used in your AI and ML models. When you register features and models in Unity Catalog, you get built-in governance, lineage, point-in-time joins, and cross-workspace feature sharing and discovery.

You can author features using two strategies.

Both produce Unity Catalog-governed features that publish to the [Online Feature Store](<../online_feature_store/_index.md>). See  [Choose an authoring strategy](<_index.md>).

- [Feature Views](<../feature_views/_index.md>), which define features declaratively and let Databricks compute and manage the feature pipelines for you.
- [Feature tables](<../feature_tables_uc/_index.md>), which you populate yourself by writing feature values to a Delta table.

With Databricks, the entire model training workflow takes place on a single platform, including:

- Data pipelines that ingest raw data, create feature tables, train models, and perform batch inference.
- Model and feature serving endpoints that are available with a single click and that provide milliseconds of latency.
- Data and model monitoring.

When you use features from Databricks Feature Store to train models, the model automatically tracks lineage to the features that were used in training. At inference time, the model automatically looks up the latest feature values. Databricks Feature Store also provides on-demand computation of features for real-time applications, handling all feature computation tasks. This eliminates training/serving skew, ensuring that the feature computations used at inference are the same as those used during model training. It also significantly simplifies the client-side code, as all feature lookups and computation are handled by Databricks Feature Store.

Note

This page describes Databricks Feature Store for workspaces that are enabled for Unity Catalog. If your workspace is not enabled for Unity Catalog, see [Workspace Feature Store (deprecated)](<../workspace_feature_store.md>).

## Sections (read in order)

1. [Conceptual overview + Choose an authoring strategy](<01_Conceptual_overview_Choose_an_auth.md>)
2. [Tutorials](<02_Tutorials.md>)
3. [Supported data types](<03_Supported_data_types.md>)
