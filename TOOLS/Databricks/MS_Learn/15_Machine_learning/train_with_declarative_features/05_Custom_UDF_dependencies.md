---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_with_declarative_features/05_Custom_UDF_dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with Feature Views - Custom UDF dependencies

[← Train with FeatureViewSource features](<04_Train_with_FeatureViewSource_featu.md>) · [Training with streaming features →](<06_Training_with_streaming_features.md>) · section 5/6 of [Train models with Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Train machine learning models with Databricks Feature Views, using create\_training\_set for point-in-time correct feature computation and automatic lookup.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For offline computation, declare Python packages in the Unity Catalog UDF's [`ENVIRONMENT` clause](<../../23_Developers/unity_catalog/_index.md>). Installing a package in the notebook alone does not install it in the UDF environment.

For model serving, also pass the required packages explicitly to `log_model`. Neither the UDF's `ENVIRONMENT` nor a named feature spec containing Feature Views automatically supplies these model requirements. Include dependencies needed by upstream UDFs as well as the requested feature outputs.

After training a scikit-learn model on `transaction_training_set.load_df()`, log it with that same training set. Include NumPy and a compatible lookup package:

```python
import mlflow

fe.log_model(
    model=model,
    artifact_path="transaction_model",
    flavor=mlflow.sklearn,
    training_set=transaction_training_set,
    registered_model_name="main.ecommerce.transaction_model",
    extra_pip_requirements=[
        "numpy==1.26.4",
        "databricks-feature-lookup>=1.15.0",
    ],
)
```

Serving endpoints should automatically pick up `databricks-feature-lookup` version 1.15.0 or later, which supports on-demand Unity Catalog UDF computation for RequestSource features. Keep your UDF package versions consistent between offline and serving environments to avoid differences in computed values. For Feature Serving endpoints without a model, declare packages on `create_feature_spec` instead. See [Add Python dependencies](<../feature_function_serving/_index.md>).
