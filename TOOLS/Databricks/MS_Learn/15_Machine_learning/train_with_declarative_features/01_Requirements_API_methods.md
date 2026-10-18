---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_with_declarative_features/01_Requirements_API_methods"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with Feature Views - Requirements + API methods

[← overview](<_index.md>) · [Example workflow →](<02_Example_workflow.md>) · section 1/6 of [Train models with Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Train machine learning models with Databricks Feature Views, using create\_training\_set for point-in-time correct feature computation and automatic lookup.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Features must be created as Feature Views. See [Feature Views](<../feature_views/_index.md>).
- For `CustomUDF` and `FeatureViewSource` requirements, see the [Feature Views API reference](<../feature_views_api_reference/06_Feature_View_API_Supported_functio.md#customudf>).

### `create_training_set()`

After you [create Feature Views](<../feature_views/_index.md>), the next step is to create training data for your model. To do this, pass a labeled dataset to `create_training_set`, which automatically ensures point-in-time accurate computation of each feature value.

For example:

```python
FeatureEngineeringClient.create_training_set(
    df: DataFrame,                                # DataFrame with training data
    features: Optional[List[Feature]],            # List of Feature objects
    label: Union[str, List[str], None],           # Label column name(s)
    exclude_columns: Optional[List[str]] = None,  # Optional: columns to exclude
) -> TrainingSet
```

Call `TrainingSet.load_df` to join original training data with point-in-time dynamically computed features.

The `df` argument must meet the following requirements:

- Must contain all entity columns referenced by feature definitions.
- Must contain the timeseries column referenced by feature definitions.
- Must contain all columns declared in any `RequestSource` schema. Types are validated against the declared schema. Mismatches raise an error (no implicit casting).
- Should contain label column(s).
- The set of entity column names, timeseries column names, and request feature column names must be globally unique across all sources.

**Point-in-time correctness:** For aggregation and `ColumnSelection` features backed by a table source, features are computed using only source data available before each row's timestamp, to prevent future data leakage into model training. For `RequestSource` features, the value is taken directly from the labeled DataFrame row.

### `log_model()`

Use MLflow to log a model with feature metadata for lineage tracking and automatic feature lookup during inference:

```python
FeatureEngineeringClient.log_model(
    model,                                    # Trained model object
    artifact_path: str,                       # Path to store model artifact
    flavor: ModuleType,                       # MLflow flavor module (e.g., mlflow.sklearn)
    training_set: TrainingSet,                # TrainingSet used for training
    registered_model_name: Optional[str],     # Optional: register model in Unity Catalog
    extra_pip_requirements: Optional[List[str]] = None, # Optional: Additional serving dependencies
)
```

The `flavor` parameter specifies the [MLflow model flavor](https://mlflow.org/docs/latest/models.html#built-in-model-flavors) module to use, such as `mlflow.sklearn` or `mlflow.xgboost`.

Models logged with a `TrainingSet` automatically track lineage to the features used in training. When the training set includes `RequestSource` features, the `RequestSource` columns are added to the MLflow model signature as required inputs. This ensures the serving endpoint's API schema reflects the fields callers must provide at inference time. For details, see [Train models with feature tables](<../train_models_with_feature_store/_index.md>).

For `FeatureViewSource`, register the derived feature and its upstream features before logging a model. Request inputs needed by transitive dependencies are also required at inference time. See [Custom UDF dependencies](#custom-udf-dependencies) for model package requirements.

### `score_batch()`

Perform batch inference with automatic feature lookup:

```python
FeatureEngineeringClient.score_batch(
    model_uri: str,                           # URI of logged model
    df: DataFrame,                            # DataFrame with entity keys and timestamps
) -> DataFrame
```

`score_batch` uses the feature metadata stored with the model to automatically compute point-in-time correct features for inference, ensuring consistency with training. For details, see [Train models with feature tables](<../train_models_with_feature_store/_index.md>).
