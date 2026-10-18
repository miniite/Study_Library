---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray_mlflow/01_Integrate_Ray_Core_and_MLflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integrate MLflow and Ray - Integrate Ray Core and MLflow

[← overview](<_index.md>) · [Ray Train and MLflow →](<02_Ray_Train_and_MLflow.md>) · section 1/3 of [Integrate MLflow and Ray](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to integrate MLflow and Ray to track distributed AI workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ray Core provides the foundational building blocks for general-purpose distributed applications. It allows you to scale Python functions and classes across multiple nodes.

This section describes the following patterns to integrate Ray Core and MLflow:

- Log MLflow models from the Ray driver process
- Log MLflow models from child runs

### Log MLflow from the Ray driver process

It's generally best to log MLflow models from the driver process rather than from worker nodes. This is due to the added complexity of passing stateful references to the remote workers.

For instance, the following code fails because the MLflow Tracking Server isn't initialized using the `MLflow Client` from within worker nodes.

```python
import mlflow

@ray.remote
def example_logging_task(x):
# ...

 # This method will fail
 mlflow.log_metric("x", x)
 return x

with mlflow.start_run() as run:
 ray.get([example_logging_task.remote(x) for x in range(10)])
```

Instead, return the metrics to the driver node. The metrics and metadata are generally small enough to transfer back to the driver without causing memory issues.

Take the example shown above and update it to log the returned metrics from a Ray task:

```python
import mlflow

@ray.remote
def example_logging_task(x):
 # ...
 return x

with mlflow.start_run() as run:
  results = ray.get([example_logging_task.remote(x) for x in range(10)])
  for x in results:
    mlflow.log_metric("x", x)
```

For tasks that require saving large artifacts, such as a large Pandas table, images, plots, or models, Databricks recommends persisting the artifact as a file. Then, either reload the artifact within the driver context or directly log the object with MLflow by specifying the path to the saved file.

```python
import mlflow

@ray.remote
def example_logging_task(x):
    # ...
    # Create a large object that needs to be stored
    with open("/Volumes/<catalog>/<schema>/<volume>/myLargeFilePath.txt", "w") as f:
        f.write(myLargeObject)
    return x

with mlflow.start_run() as run:
    results = ray.get([example_logging_task.remote(x) for x in range(10)])
    for x in results:
        mlflow.log_metric("x", x)
        # Directly log the saved file by specifying the path
        mlflow.log_artifact("/Volumes/<catalog>/<schema>/<volume>/myLargeFilePath.txt")
```

### Log Ray tasks as MLflow child runs

You can integrate Ray Core with MLflow by using child runs. This involves the following steps:

1. Create a parent run: Initialize a parent run in the driver process. This run acts as a hierarchical container for all subsequent child runs.
2. Create child runs: Within each Ray task, initiate a child run under the parent run. Each child run can independently log its own metrics.

To implement this approach, ensure that each Ray task receives the necessary client credentials and the parent `run_id`. This setup establishes the hierarchical parent-child relationship between runs. The following code snippet demonstrates how to retrieve the credentials and pass along the parent `run_id`:

```python
from mlflow.utils.databricks_utils import get_databricks_env_vars
mlflow_db_creds = get_databricks_env_vars("databricks")

username = "" # Username path
experiment_name = f"/Users/{username}/mlflow_test"

mlflow.set_experiment(experiment_name)

@ray.remote
def ray_task(x, run_id):
    import os

    # Set the MLflow credentials within the Ray task
    os.environ.update(mlflow_db_creds)
    # Set the active MLflow experiment within each Ray task
    mlflow.set_experiment(experiment_name)
    # Create nested child runs associated with the parent run_id
    with mlflow.start_run(run_id=run_id, nested=True):
        # Log metrics to the child run within the Ray task
        mlflow.log_metric("x", x)

    return x

# Start parent run on the main driver process
with mlflow.start_run() as run:
    # Pass the parent run's run_id to each Ray task
    results = ray.get([ray_task.remote(x, run.info.run_id) for x in range(10)])
```
