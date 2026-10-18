---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry_example/03_Register_and_manage_the_model_usin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry example - Register and manage the model using the MLflow API

[← Register and manage the model using the MLflow UI](<02_Register_and_manage_the_model_usin.md>) · [Load versions of the registered model using the API →](<04_Load_versions_of_the_registered_mo.md>) · section 3/7 of [Workspace Model Registry example](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to use the Workspace MLflow Model Registry to build a machine learning application that forecasts the daily power output of a wind farm.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example](https://learn.microsoft.com/en-us/azure/databricks/mlflow/workspace-model-registry-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### In this section:

- [Define the model's name programmatically](#define-the-models-name-programmatically)
- [Register the model](#register-the-model)
- [Add model and model version descriptions using the API](#add-model-and-model-version-descriptions-using-the-api)
- [Transition a model version and retrieve details using the API](#transition-a-model-version-and-retrieve-details-using-the-api)

### Define the model's name programmatically

Now that the model has been registered and transitioned to **Production**, you can reference it using MLflow programmatic APIs. Define the registered model's name as follows:

```python
model_name = "power-forecasting-model"
```

### Register the model

```python
model_name = get_model_name()

import mlflow

# The default path where the MLflow autologging function stores the TensorFlow Keras model
artifact_path = "model"
model_uri = "runs:/{run_id}/{artifact_path}".format(run_id=run_id, artifact_path=artifact_path)

model_details = mlflow.register_model(model_uri=model_uri, name=model_name)

import time
from mlflow.tracking.client import MlflowClient
from mlflow.entities.model_registry.model_version_status import ModelVersionStatus

# Wait until the model is ready
def wait_until_ready(model_name, model_version):
  client = MlflowClient()
  for _ in range(10):
    model_version_details = client.get_model_version(
      name=model_name,
      version=model_version,
    )
    status = ModelVersionStatus.from_string(model_version_details.status)
    print("Model status: %s" % ModelVersionStatus.to_string(status))
    if status == ModelVersionStatus.READY:
      break
    time.sleep(1)

wait_until_ready(model_details.name, model_details.version)
```

### Add model and model version descriptions using the API

```python
from mlflow.tracking.client import MlflowClient

client = MlflowClient()
client.update_registered_model(
  name=model_details.name,
  description="This model forecasts the power output of a wind farm based on weather data. The weather data consists of three features: wind speed, wind direction, and air temperature."
)

client.update_model_version(
  name=model_details.name,
  version=model_details.version,
  description="This model version was built using TensorFlow Keras. It is a feed-forward neural network with one hidden layer."
)
```

### Transition a model version and retrieve details using the API

```python
client.transition_model_version_stage(
  name=model_details.name,
  version=model_details.version,
  stage='production',
)
model_version_details = client.get_model_version(
  name=model_details.name,
  version=model_details.version,
)
print("The current model stage is: '{stage}'".format(stage=model_version_details.current_stage))

latest_version_info = client.get_latest_versions(model_name, stages=["production"])
latest_production_version = latest_version_info[0].version
print("The latest production version of the model '%s' is '%s'." % (model_name, latest_production_version))
```
