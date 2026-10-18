---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_feature_store"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Feature Store (deprecated)

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Databricks Workspace Feature Store (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This documentation covers the Workspace Feature Store. Workspace Feature Store is available only for workspaces created before August 19, 2024, 4:00:00 PM (UTC).

Workspace Feature Store is deprecated. Databricks recommends using [Feature Engineering in Unity Catalog](<feature_tables_uc/_index.md>).

Workspace Feature Store is fully integrated with other components of Azure Databricks and provides the following benefits:

- Discoverability. The Feature Store UI, accessible from the Databricks workspace, lets you browse and search for existing features.
- Lineage. When you create a feature table in Azure Databricks, the data sources used to create the feature table are saved and accessible. For each feature in a feature table, you can also access the models, notebooks, jobs, and endpoints that use the feature.
- Integration with model scoring and serving. When you use features from Feature Store to train a model, the model is packaged with feature metadata. When you use the model for batch scoring or online inference, it automatically retrieves features from Feature Store. The caller does not need to know about them or include logic to look up or join features to score new data. This makes model deployment and updates much easier.
- Point-in-time lookups. Feature Store supports time series and event-based use cases that require point-in-time correctness.

The typical machine learning workflow using Feature Store follows this path:

1. Write code to convert raw data into features and create a Spark DataFrame containing the desired features.
2. [Write the DataFrame as a feature table in the Workspace Feature Store](<feature_tables/_index.md>).
3. Train a model using features from the feature store. When you do this, the model stores the specifications of features used for training. When the model is used for inference, it automatically joins features from the appropriate feature tables.
4. Register model in [Model Registry](<workspace_model_registry/_index.md>).

You can now use the model to make predictions on new data. For batch use cases, the model automatically retrieves the features it needs from Feature Store.

![Feature Store workflow for batch machine learning use cases.](<../_media/feature_store_flow_gcp_c0d9f8_354328.png>)

For real-time serving use cases, publish the features to an online store. See [Databricks Online Feature Stores](<online_feature_store/_index.md>).

At inference time, the model reads pre-computed features from the online store and joins them with the data provided in the client request to the model serving endpoint.

![Feature Store flow for machine learning models that are served.](<../_media/feature_store_flow_with_online_store_516_b8aec8.png>)

## Start using Workspace Feature Store

To get started, try these example notebooks. The basic notebook steps you through how to create a feature table, use it to train a model, and then perform batch scoring using automatic feature lookup. It also introduces you to the Feature Engineering UI and shows how you can use it to search for features and understand how features are created and used.

#### Basic Workspace Feature Store example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-basic-example.html)

The taxi example notebook illustrates the process of creating features, updating them, and using them for model training and batch inference.

#### Workspace Feature Store taxi example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-taxi-example.html)

## Supported data types

For supported data types, see [Supported data types](<feature_store/03_Supported_data_types.md#supported-data-types>).
