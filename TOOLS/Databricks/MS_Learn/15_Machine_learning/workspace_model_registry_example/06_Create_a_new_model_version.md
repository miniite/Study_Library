---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry_example/06_Create_a_new_model_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry example - Create a new model version

[← Forecast power output with the production model](<05_Forecast_power_output_with_the_pro.md>) · [Archive and delete models →](<07_Archive_and_delete_models.md>) · section 6/7 of [Workspace Model Registry example](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to use the Workspace MLflow Model Registry to build a machine learning application that forecasts the daily power output of a wind farm.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example](https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Classical machine learning techniques are also effective for power forecasting. The following code trains a random forest model using scikit-learn and registers it with the MLflow Model Registry via the `mlflow.sklearn.log_model()` function.

```python
import mlflow.sklearn
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error

with mlflow.start_run():
  n_estimators = 300
  mlflow.log_param("n_estimators", n_estimators)

  rand_forest = RandomForestRegressor(n_estimators=n_estimators)
  rand_forest.fit(X_train, y_train)

  val_x, val_y = get_validation_data()
  mse = mean_squared_error(rand_forest.predict(val_x), val_y)
  print("Validation MSE: %d" % mse)
  mlflow.log_metric("mse", mse)

  # Specify the `registered_model_name` parameter of the `mlflow.sklearn.log_model()`
  # function to register the model with the MLflow Model Registry. This automatically
  # creates a new model version
  mlflow.sklearn.log_model(
    sk_model=rand_forest,
    artifact_path="sklearn-model",
    registered_model_name=model_name,
  )
```

### Fetch the new model version ID using MLflow Model Registry search

```python
from mlflow.tracking.client import MlflowClient
client = MlflowClient()

model_version_infos = client.search_model_versions("name = '%s'" % model_name)
new_model_version = max([model_version_info.version for model_version_info in model_version_infos])

wait_until_ready(model_name, new_model_version)
```

### Add a description to the new model version

```python
client.update_model_version(
  name=model_name,
  version=new_model_version,
  description="This model version is a random forest containing 100 decision trees that was trained in scikit-learn."
)
```

### Transition the new model version to Staging and test the model

Before deploying a model to a production application, it is often best practice to test it in a staging environment. The following code transitions the new model version to **Staging** and evaluates its performance.

```python
client.transition_model_version_stage(
  name=model_name,
  version=new_model_version,
  stage="Staging",
)

forecast_power(model_name, "Staging")
```

### Deploy the new model version to Production

After verifying that the new model version performs well in staging, the following code transitions the model to **Production** and uses the exact same application code from the [Forecast power output with the production model](#forecast-power-output-with-the-production-model) section to produce a power forecast.

```python
client.transition_model_version_stage(
  name=model_name,
  version=new_model_version,
  stage="production",
)

forecast_power(model_name, "production")
```

There are now two model versions of the forecasting model in the **Production** stage: the model version trained in Keras model and the version trained in scikit-learn.

![Product model versions](<../../_media/multiple_prod_stage_6503f7_72e7ca.png>)

Note

When referencing a model by stage, the MLflow Model Model Registry automatically uses the latest production version. This enables you to update your production models without changing any application code.
