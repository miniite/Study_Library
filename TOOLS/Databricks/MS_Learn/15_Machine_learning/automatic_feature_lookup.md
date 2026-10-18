---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automatic_feature_lookup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/automatic-feature-lookup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model Serving with automatic feature lookup

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/automatic-feature-lookup)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks Model Serving automatically looks up feature values from a Databricks Online Feature Store or a third-party online store when scoring a model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/automatic-feature-lookup](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/automatic-feature-lookup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Model Serving](<model_serving/_index.md>) can automatically look up feature values from a [Databricks Online Feature Store](<online_feature_store/_index.md>) or a [third-party online store](<third_party_online_stores.md>). For real-time serving of feature values, Databricks recommends using [Databricks Online Feature Stores](<online_feature_store/_index.md>).

## Requirements

- The model must have been logged with `FeatureEngineeringClient.log_model` (for Feature Engineering in Unity Catalog) or `FeatureStoreClient.log_model` (for legacy Workspace Feature Store), requires v0.3.5 and above).

- For third-party online stores, the online store must be [published with read-only credentials](<fs_authentication.md#provide-online-store-credentials-using-databricks-secrets>).

Note

You can publish the feature table at any time prior to model deployment, including after model training.

## Automatic feature lookup

Azure Databricks [Model Serving](<model_serving/_index.md>) supports automatic feature lookup from these online stores:

- [Databricks Online Feature Store](<online_feature_store/_index.md>)
- Azure Cosmos DB (v0.5.0 and above)

Automatic feature lookup is supported for the following data types:

- `IntegerType`
- `FloatType`
- `BooleanType`
- `StringType`
- `DoubleType`
- `LongType`
- `TimestampType`
- `DateType`
- `ShortType`
- `ArrayType`
- `MapType`

## Override feature values in online model scoring

All features required by the model (logged with `FeatureEngineeringClient.log_model` or `FeatureStoreClient.log_model`) are automatically looked up from online stores for model scoring. To override feature values when scoring a model using a REST API with [Model Serving](<create_manage_serving_endpoints/_index.md>) include the feature values as a part of the API payload.

Note

The new feature values must conform to the feature's data type as expected by the underlying model.

## Save the augmented DataFrame in the inference table

For endpoints created starting February 2025, you can configure a model serving endpoint to log the augmented DataFrame that contains the looked-up feature values and function return values. The DataFrame is saved to the inference table for the served model.

For instructions on setting this configuration, see  [Log feature lookup DataFrames to inference tables](<store_env_variable_model_serving/_index.md>).

For information about inference tables, see [Log requests and responses for serving endpoints (legacy)](<../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).

## Notebook examples

With Databricks Runtime 13.3 LTS and above, any Delta table in Unity Catalog with a primary key can be used as a feature table. When you use a table registered in Unity Catalog as a feature table, all Unity Catalog capabilities are automatically available to the feature table.

### Databricks Online Feature Store

The following notebook illustrates how to publish features to a Databricks Online Feature Store for real-time serving and automated feature lookup.

#### Databricks online store demo notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/online-feature-store.html)

### Third-party online stores

This example notebook illustrates how to publish features to a third-party online store and then serve a trained model that automatically looks up features from the online store.

#### Third-party online store example notebook (Unity Catalog)

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-with-uc-online-example-cosmosdb.html)

### Workspace Feature Store (legacy)

This example notebook illustrates how to publish features to an online store and then serve a trained model that automatically looks up features from the online store.

#### Third-party online store example notebook (Workspace Feature Store)

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-online-example-cosmosdb.html)
