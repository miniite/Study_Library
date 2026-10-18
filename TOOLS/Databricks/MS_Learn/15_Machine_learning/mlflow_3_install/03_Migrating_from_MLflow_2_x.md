---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlflow_3_install/03_Migrating_from_MLflow_2_x"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow-3-install"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with MLflow 3 for models - Migrating from MLflow 2.x

[← How is MLflow 3 for models different from MLflow 2](<02_How_is_MLflow_3_for_models_differe.md>) · [overview ↑](<_index.md>) · section 3/3 of [Get started with MLflow 3 for models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This article describes how to install MLflow 3 and includes several demo notebooks to get started.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow-3-install](https://learn.microsoft.com/en-us/azure/databricks/mlflow/mlflow-3-install); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Although there are many new features in MLflow 3, the core concepts of experiments and runs, along with their metadata such as parameters, tags, and metrics, all remain the same. Migration from MLflow 2.x to 3.0 is very straightforward and should require minimal code changes in most cases. This section highlights some key differences from MLflow 2.x and what you should be aware of for a seamless transition.

### Logging Models

When logging models in 2.x, the `artifact_path` parameter is used.

```
with mlflow.start_run():
    mlflow.pyfunc.log_model(
        artifact_path="model",
        python_model=python_model,
        ...
    )
```

In MLflow 3, use `name` instead, which allows the model to later be searched by name. The `artifact_path` parameter is still supported but has been deprecated. Additionally, MLflow no longer requires a run to be active when logging a model, because models have become first-class citizens in MLflow 3. You can directly log a model without first starting a run.

```
mlflow.pyfunc.log_model(
    name="model",
    python_model=python_model,
    ...
)
```

### Model artifacts

In MLflow 2.x, model artifacts are stored as run artifacts under the run's artifact path. In MLflow 3, model artifacts are now stored in a different location, under the model's artifact path instead.

```
# MLflow 2.x
experiments/
  └── <experiment_id>/
    └── <run_id>/
      └── artifacts/
        └── ... # model artifacts are stored here
# MLflow 3
experiments/
  └── <experiment_id>/
    └── models/
      └── <model_id>/
        └── artifacts/
          └── ... # model artifacts are stored here
```

It is recommended to load models with `mlflow.<model-flavor>.load_model` using the model URI returned by `mlflow.<model-flavor>.log_model` to avoid any issues. This model URI is of the format `models:/<model_id>` (rather than `runs:/<run_id>/<artifact_path>` as in MLflow 2.x) and can also be constructed manually if only the model ID is available.

### Model registry

In MLflow 3, the default registry URI is now `databricks-uc`, meaning the MLflow Model Registry in Unity Catalog will be used (see [Manage model lifecycle in Unity Catalog](<../manage_model_lifecycle/_index.md>) for more details). The names of models registered in Unity Catalog are of the form `<catalog>.<schema>.<model>`. When calling APIs that require a registered model name, such as `mlflow.register_model`, this full, three-level name is used.

For workspaces that have Unity Catalog enabled and whose [default catalog](<../../06_Data_guides/default.md>) is in Unity Catalog, you can also use `<model>` as the name and the default catalog and schema will be inferred (no change in behavior from MLflow 2.x). If your workspace has Unity Catalog enabled but its [default catalog](<../../06_Data_guides/default.md>) is not configured to be in Unity Catalog, you will need to specify the full three-level name.

Databricks recommends using the MLflow Model Registry in Unity Catalog for managing the lifecycle of your models.

If you want to continue using the [Workspace Model Registry (legacy)](<../workspace_model_registry/_index.md>), use one of the following methods to set the registry URI to `databricks`:

- Use `mlflow.set_registry_uri("databricks")`.
- Set the environment variable [MLFLOW\_REGISTRY\_URI](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.environment_variables.html#mlflow.environment_variables.MLFLOW_REGISTRY_URI).
- To set the environment variable for registry URI at scale, you can use [init scripts](<../../18_Compute/init_scripts.md>). This requires [all-purpose compute](<../../18_Compute/compute.md>).

### Other important changes

- MLflow 3 clients can load all runs, models, and traces logged with MLflow 2.x clients. However, the reverse is not necessarily true, so models and traces logged with MLflow 3 clients may not be able to be loaded with older 2.x client versions.
- The `mlflow.evaluate` API has been deprecated. For traditional ML or deep learning models, use `mlflow.models.evaluate` which maintains full compatibility with the original `mlflow.evaluate` API. For LLMs or AI applications, use the `mlflow.genai.evaluate` API instead.
- The `run_uuid` attribute has been removed from the `RunInfo` object. Use `run_id` instead in your code.

## Install MLflow 3

To use MLflow 3, you must update the package to use the correct (>= 3.0) version. The following lines of code must be executed each time a notebook is run:

```python
%pip install mlflow>=3.0 --upgrade
dbutils.library.restartPython()
```

## Example notebooks

The following pages illustrate the MLflow 3 model tracking workflow for traditional ML and deep learning. Each page includes an example notebook.

- [MLflow 3 traditional ML workflow](<../mlflow3_ml_workflow.md>).
- [MLflow 3 deep learning workflow](<../../04_Get_started_tutorials/mlflow3_dl_workflow.md>).

## Limitation

While Spark model logging (`mlflow.spark.log_model`) continues to work in MLflow 3, it does not use the new `LoggedModel` concept. Models logged using Spark model logging continue to use MLflow 2.x runs and run artifacts.

## Additional resources

To learn more about the new features of MLflow 3, see the following articles:

- [Track and compare models using MLflow Logged Models](<../logged_model/_index.md>).
- [Model Registry improvements with MLflow 3](<../model_registry_3.md>).
- [MLflow 3 deployment jobs](<../deployment_job/_index.md>).
