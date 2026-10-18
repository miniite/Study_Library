---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_models/02_Log_ML_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom models overview - Log ML models

[← What are custom models?](<01_What_are_custom_models.md>) · [Compute type →](<03_Compute_type.md>) · section 2/7 of [Custom models overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about logging custom models, compute types, dependencies, and expectations for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are different methods to log your ML model for model serving. The following list summarizes the supported methods and examples.

- **Autologging** This method is automatically enabled when using Databricks Runtime for ML.

  ```python
  import mlflow
  from sklearn.ensemble import RandomForestRegressor
  from sklearn.datasets import load_iris

  iris = load_iris()
  model = RandomForestRegressor()
  model.fit(iris.data, iris.target)
  ```
- **Log using MLflow's built-in flavors**. You can use this method if you want to manually log the model for more detailed control.

  ```python
  import mlflow
  from sklearn.ensemble import RandomForestClassifier
  from sklearn.datasets import load_iris

  iris = load_iris()
  model = RandomForestClassifier()
  model.fit(iris.data, iris.target)

  with mlflow.start_run():
      mlflow.sklearn.log_model(model, "random_forest_classifier")
  ```
- **Custom logging with `pyfunc`**. You can use this method for deploying arbitrary python code models or deploying additional code alongside your model.

  ```python
    import mlflow
    import mlflow.pyfunc

    class Model(mlflow.pyfunc.PythonModel):
        def predict(self, context, model_input):
            return model_input * 2

    with mlflow.start_run():
        mlflow.pyfunc.log_model("custom_model", python_model=Model())
  ```

### Feature Store integration

When you log a model with the [Feature Engineering client](<../train_with_declarative_features/_index.md>), Databricks captures the lineage between the features and the model.

After you deploy the logged model, Model Serving looks up or computes feature values automatically. See [Model Serving with automatic feature lookup](<../automatic_feature_lookup.md>).

### Signature and input examples

Adding a signature and input example to MLflow is recommended. Signatures are necessary for logging models to the Unity Catalog.

The following is a signature example:

```python
from mlflow.models.signature import infer_signature

signature = infer_signature(training_data, model.predict(training_data))
mlflow.sklearn.log_model(model, "model", signature=signature)
```

The following is an input example:

```python
input_example = {"feature1": 0.5, "feature2": 3}
mlflow.sklearn.log_model(model, "model", input_example=input_example)
```
