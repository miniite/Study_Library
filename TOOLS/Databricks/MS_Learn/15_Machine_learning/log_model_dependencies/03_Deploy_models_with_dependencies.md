---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/log_model_dependencies/03_Deploy_models_with_dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log model dependencies - Deploy models with dependencies

[← Log non-Python package model dependencies](<02_Log_non_Python_package_model_depen.md>) · [overview ↑](<_index.md>) · section 3/3 of [Log model dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to log a model and its dependencies alongside the model artifact to ensure they are available and reproducible in your production environment; for example when deploying a model from the MLflow Tracking Server or Model Registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies](https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When deploying a model from the MLflow Tracking Server or Model Registry, you need to ensure that the deployment environment has the right dependencies installed. The simplest path may depend on your deployment mode: batch/streaming or online serving, and on the types of dependencies.

For all deployment modes, Databricks recommends running inference on the same runtime version that you used during training, since the Databricks Runtime in which you created your model has various libraries already installed. MLflow in Databricks automatically saves that runtime version in the `MLmodel` metadata file in a `databricks_runtime` field, such as `databricks_runtime: 10.2.x-cpu-ml-scala2.12`.

### Online serving: Model Serving

Databricks offers [Model Serving](<../model_serving/_index.md>), where your MLflow machine learning models are exposed as scalable REST API endpoints.

For Python dependencies in the `requirements.txt` file, Databricks and MLflow handle everything for public PyPI dependencies. Similarly, if you specified `.py` files or Python wheel files when logging the model by using `code_paths` (or `code_path` in MLflow 2.x), MLflow loads those dependencies for you automatically.

Important

Databricks Runtime ML runtimes include `mlflow-skinny` by default rather than the full `mlflow` package. When you log a `pyfunc` model on one of these runtimes without specifying `pip_requirements`, MLflow captures `mlflow-skinny` in the model's `conda.yaml`, and Model Serving cannot build the container image because it requires `mlflow`. Specify `mlflow==<version>` in `pip_requirements` when you log the model. For details, see [Deploy Python code with Model Serving](<../deploy_custom_python_code.md>).

For these model serving scenarios, see the following:

- [Use custom Python libraries with Model Serving](<../private_libraries_model_serving.md>)
- [Package custom artifacts and files for Model Serving](<../model_serving_custom_artifacts.md>)

### Online serving: third-party systems or Docker containers

If your scenario requires serving to third-party serving solutions or your own Docker-based solution, you can export your model as a Docker container.

Databricks recommends the following for third-party serving that automatically handles Python dependencies. However, for non-Python dependencies, the container needs to be modified to include them.

- MLflow's Docker integration for Docker-based serving solution: [MLflow models build-docker](https://mlflow.org/docs/latest/cli.html#mlflow-models-build-docker)

- Azure Machine Learning's MLflow integration:
  - [Deploy to Azure Container Instance (ACI)](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-mlflow-models)
  - [Deploy to Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-mlflow-models)

### Batch and streaming jobs

Batch and streaming scoring should be run as [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>). A notebook job often suffices, and the simplest way to prepare code is to use the [Databricks Model Registry](<../workspace_model_registry/06_Use_model_for_inference.md#use-model-for-inference>) to generate a scoring notebook.

The following describes the process and the steps to follow to ensure dependencies are installed and applied accordingly:

1. Start your scoring cluster with the same Databricks Runtime version used during training. Read the `databricks_runtime` field from the `MLmodel` metadata file, and start a cluster with that runtime version.

   - This can be done manually in the cluster configuration or automated with custom logic. For automation, the runtime version format that you read from the metadata file in the [Jobs API](https://docs.databricks.com/api/workspace/jobs) and [Clusters API](https://docs.databricks.com/api/workspace/clusters).
2. Next, install any non-Python dependencies. To ensure your non-Python dependencies are accessible to your deployment environment, you can either:

   - Manually install the non-Python dependencies of your model on the Databricks cluster as part of the cluster configuration before running inference.
   - Alternatively, you can write custom logic in your scoring job deployment to automate the installation of the dependencies onto your cluster. Assuming you saved your non-Python dependencies as artifacts as described in [Log non-Python package model dependencies](#log-non-python), this automation can install libraries using the [Libraries API](https://docs.databricks.com/api/workspace/libraries). Or, you can write specific code to generate a [cluster-scoped initialization script](<../../18_Compute/cluster_scoped.md>) to install the dependencies.
3. Your scoring job installs the Python dependencies in the job execution environment. In Databricks, the Model Registry allows you to generate a notebook for inference which does this for you.

   - When you use the Databricks Model Registry to [generate a scoring notebook](<../workspace_model_registry/06_Use_model_for_inference.md#use-model-for-inference>), the notebook contains code to install the Python dependencies in the model's `requirements.txt` file. For your notebook job for batch or streaming scoring, this code initializes your notebook environment, so that the model dependencies are installed and ready for your model.
4. MLflow handles any custom Python code included in `code_paths` (or `code_path` in MLflow 2.x) in `log_model`. This code is added to the Python path when the model's `predict()` method is called. You can also do this manually by either:

   - Calling [mlflow.pyfunc.spark\_udf](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.spark_udf) with the `env_manager=['virtualenv'/'conda']` argument.
   - Extracting the requirements using [mlflow.pyfunc.get\_model\_dependencies](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.get_model_dependencies) and installing them using [%pip install](<../../18_Compute/notebooks_python_libraries/_index.md>).

   Note

   If you specified `.py` files or Python wheel files when logging the model using `code_paths` or `code_path`, MLflow loads those dependencies for you automatically.
