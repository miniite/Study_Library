---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/12_Training_and_inference_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Training and inference API

[← Data sources - `FeatureViewSource`](<11_Data_sources_FeatureViewSource.md>) · [Time windows →](<13_Time_windows.md>) · section 12/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`create_training_set` and `score_batch` compute point-in-time correct feature values on demand from the source data. For features that support offline materialization, such as sliding window aggregations on delta table sources, materializing features first to an offline store improves the performance of both operations. When materialized offline features are available, the operations read precomputed offline data instead of recomputing feature values from source. See [Materialize Feature Views](<../materialized_features/_index.md>) to materialize features to an offline store.

### `create_training_set()`

Creates a training dataset with point-in-time correct feature computation. For details, see [Train models with Feature Views](<../train_with_declarative_features/_index.md>).

```python
FeatureEngineeringClient.create_training_set(
    df: DataFrame,                                # DataFrame with training data
    features: Optional[List[Feature]],            # List of Feature objects
    label: Union[str, List[str], None],           # Label column name(s)
    exclude_columns: Optional[List[str]] = None,  # Optional: columns to exclude
) -> TrainingSet
```

### `log_model()`

Logs a model with feature metadata for lineage tracking and automatic feature lookup during inference. For details, see [Train models with Feature Views](<../train_with_declarative_features/_index.md>).

```python
FeatureEngineeringClient.log_model(
    model,                                    # Trained model object
    artifact_path: str,                       # Path to store model artifact
    flavor: ModuleType,                       # MLflow flavor module (e.g., mlflow.sklearn)
    training_set: TrainingSet,                # TrainingSet used for training
    registered_model_name: Optional[str],     # Optional: register model in Unity Catalog
)
```

### `score_batch()`

Performs offline batch inference with automatic feature lookup. Uses the feature metadata stored with the model to compute point-in-time correct features, ensuring consistency with training.

```python
FeatureEngineeringClient.score_batch(
    model_uri: str,                           # URI of logged model (e.g., "models:/catalog.schema.model/1")
    df: DataFrame,                            # DataFrame with entity keys and timestamps
) -> DataFrame
```

The input DataFrame must contain the entity and timeseries columns used during training. Features are automatically computed from the source data.

```python
fe = FeatureEngineeringClient()

# Batch scoring with automatic feature lookup
predictions = fe.score_batch(
    model_uri="models:/main.ecommerce.fraud_model/1",
    df=inference_df,
)
predictions.display()
```
