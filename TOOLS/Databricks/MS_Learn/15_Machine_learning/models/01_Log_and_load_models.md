---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/models/01_Log_and_load_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log, load, and register MLflow models - Log and load models

[← overview](<_index.md>) · [Register models in the Model Registry →](<02_Register_models_in_the_Model_Regis.md>) · section 1/3 of [Log, load, and register MLflow models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to log, load and register MLflow models for model deployment. This article also includes guidance on how to log model dependencies so they are reproduced in your deployment environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/models](https://learn.microsoft.com/en-us/azure/databricks/mlflow/models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you log a model, MLflow automatically logs `requirements.txt` and `conda.yaml` files. You can use these files to recreate the model development environment and reinstall dependencies using `virtualenv` (recommended) or `conda`.

Important

Anaconda Inc. updated their [terms of service](https://www.anaconda.com/terms-of-service) for anaconda.org channels. Based on the new terms of service you may require a commercial license if you rely on Anaconda's packaging and distribution. See [Anaconda Commercial Edition FAQ](https://www.anaconda.com/blog/anaconda-commercial-edition-faq) for more information. Your use of any Anaconda channels is governed by their terms of service.

MLflow models logged before [v1.18](https://mlflow.org/news/2021/06/18/1.18.0-release/index.html) (Databricks Runtime 8.3 ML or earlier) were by default logged with the conda `defaults` channel (<https://repo.anaconda.com/pkgs/>) as a dependency. Because of this license change, Databricks has stopped the use of the `defaults` channel for models logged using MLflow v1.18 and above. The default channel logged is now `conda-forge`, which points at the community managed <https://conda-forge.org/>.

If you logged a model before MLflow v1.18 without excluding the `defaults` channel from the conda environment for the model, that model may have a dependency on the `defaults` channel that you may not have intended.
To manually confirm whether a model has this dependency, you can examine `channel` value in the `conda.yaml` file that is packaged with the logged model. For example, a model's `conda.yaml` with a `defaults` channel dependency may look like this:

```yaml
channels:
- defaults
dependencies:
- python=3.8.8
- pip
- pip:
    - mlflow
    - scikit-learn==0.23.2
    - cloudpickle==1.6.0
      name: mlflow-env
```

Because Databricks can not determine whether your use of the Anaconda repository to interact with your models is permitted under your relationship with Anaconda, Databricks is not forcing its customers to make any changes. If your use of the Anaconda.com repo through the use of Databricks is permitted under Anaconda's terms, you do not need to take any action.

If you would like to change the channel used in a model's environment, you can re-register the model to the model registry with a new `conda.yaml`. You can do this by specifying the channel in the `conda_env` parameter of `log_model()`.

For more information on the `log_model()` API, see the MLflow documentation for the model flavor you are working with, for example, [log\_model for scikit-learn](https://www.mlflow.org/docs/latest/python_api/mlflow.sklearn.html#mlflow.sklearn.log_model).

For more information on `conda.yaml` files, see the [MLflow documentation](https://www.mlflow.org/docs/latest/models.html#additional-logged-files).

### API commands

To log a model to the MLflow [tracking server](<../tracking/_index.md>), use `mlflow.<model-type>.log_model(model, ...)`.

To load a previously logged model for inference or further development, use `mlflow.<model-type>.load_model(modelpath)`, where `modelpath` is one of the following:

- a model path (such as `models:/{model_id}`) ([MLflow 3](<../mlflow_3_install/_index.md>) only)
- a run-relative path (such as `runs:/{run_id}/{model-path}`)
- a Unity Catalog volumes path (such as `dbfs:/Volumes/catalog_name/schema_name/volume_name/{path_to_artifact_root}/{model_path}`)
- an MLflow-managed artifact storage path beginning with `dbfs:/databricks/mlflow-tracking/`
- a [registered model](<../workspace_model_registry/_index.md>) path (such as `models:/{model_name}/{model_stage}`).

For Python MLflow models, an additional option is to use `mlflow.pyfunc.load_model()` to load the model as a generic Python function.

You can use the following code snippet to load the model and score data points.

```python
model = mlflow.pyfunc.load_model(model_path)
model.predict(model_input)
```

As an alternative, you can export the model as an Apache Spark UDF to use for scoring on a Spark cluster,
either as a batch job or as a real-time [Spark Streaming](<../../22_Apache_Spark/concepts.md>) job.

```python
# load input data table as a Spark DataFrame
input_data = spark.table(input_table_name)
model_udf = mlflow.pyfunc.spark_udf(spark, model_path)
df = input_data.withColumn("prediction", model_udf())
```

### Log model dependencies

To accurately load a model, you should make sure the model dependencies are loaded with the correct versions into the notebook environment. In Databricks Runtime 10.5 ML and above, MLflow warns you if a mismatch is detected between the current environment and the model's dependencies.

Additional functionality to simplify restoring model dependencies is included in Databricks Runtime 11.0 ML and above. In Databricks Runtime 11.0 ML and above, for `pyfunc` flavor models, you can call `mlflow.pyfunc.get_model_dependencies` to retrieve and download the model dependencies. This function returns a path to the dependencies file which you can then install by using `%pip install <file-path>`. When you load a model as a PySpark UDF, specify `env_manager="virtualenv"` in the `mlflow.pyfunc.spark_udf` call. This restores model dependencies in the context of the PySpark UDF and does not affect the outside environment.

You can also use this functionality in Databricks Runtime 10.5 or below by manually installing [MLflow version 1.25.0 or above](https://www.mlflow.org/docs/latest/index.html):

```python
%pip install "mlflow>=1.25.0"
```

For additional information on how to log model dependencies (Python and non-Python) and artifacts, see [Log model dependencies](<../log_model_dependencies/_index.md>).

Learn how to log model dependencies and custom artifacts for model serving:

- [Deploy models with dependencies](<../log_model_dependencies/_index.md>)
- [Use custom Python libraries with Model Serving](<../private_libraries_model_serving.md>)
- [Package custom artifacts for Model Serving](<../model_serving_custom_artifacts.md>)

- [Log model dependencies](<../log_model_dependencies/_index.md>)
- [Databricks Autologging](<../databricks_autologging/_index.md>)

### Automatically generated code snippets in the MLflow UI

When you log a model in an Azure Databricks notebook, Azure Databricks automatically generates code snippets that you can copy and use to load and run the model. To view these code snippets:

1. Navigate to the Runs screen for the run that generated the model. (See [View notebook experiment](<../experiments/03_View_experiments.md#view-notebook-experiment>) for how to display the Runs screen.)
2. Scroll to the **Artifacts** section.
3. Click the name of the logged model. A panel opens to the right showing code you can use to load the logged model and make predictions on Spark or pandas DataFrames.

![Artifact panel code snippets](<../../_media/code_snippets_0cefb4_c1b3e9.png>)

### Examples

For examples of logging models, see the examples in [Track machine learning training runs examples](<../tracking/_index.md>).
