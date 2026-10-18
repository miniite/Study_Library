---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/log_model_dependencies/01_Log_Python_package_model_dependenc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log model dependencies - Log Python package model dependencies

[← overview](<_index.md>) · [Log non-Python package model dependencies →](<02_Log_non_Python_package_model_depen.md>) · section 1/3 of [Log model dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to log a model and its dependencies alongside the model artifact to ensure they are available and reproducible in your production environment; for example when deploying a model from the MLflow Tracking Server or Model Registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies](https://learn.microsoft.com/en-us/azure/databricks/mlflow/log-model-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow has native support for some Python ML libraries, where MLflow can reliably log dependencies for models that use these libraries. See [built-in model flavors](https://mlflow.org/docs/latest/models.html#built-in-model-flavors).

For example, MLflow supports scikit-learn in the [mlflow.sklearn module](https://mlflow.org/docs/latest/python_api/mlflow.sklearn.html), and the command [mlflow.sklearn.log\_model](https://mlflow.org/docs/latest/python_api/mlflow.sklearn.html#mlflow.sklearn.log_model) logs the sklearn version. The same applies for [autologging](https://mlflow.org/docs/latest/tracking.html#automatic-logging) with those ML libraries. See the [MLflow github repository](https://github.com/mlflow/mlflow/tree/master/examples) for additional examples.

Note

To enable trace logging for AI workloads, MLflow supports [OpenAI autologging](https://mlflow.org/docs/latest/llms/openai/autologging.html).

For ML libraries that can be installed with `pip install PACKAGE_NAME==VERSION`, but do not have built-in MLflow model flavors, you can log those packages using the [mlflow.pyfunc.log\_model](https://www.mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model) method. Be sure to log the requirements with the exact library version, for example, `f"nltk=={nltk.__version__}"` instead of just `nltk`.

`mlflow.pyfunc.log_model` supports logging for:

- Public and custom libraries packaged as Python egg or Python wheel files.
- Public packages on PyPI and privately hosted packages on your own PyPI server.

With [mlflow.pyfunc.log\_model](https://www.mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model), MLflow tries to infer the dependencies automatically. MLflow infers the dependencies using [mlflow.models.infer\_pip\_requirements](https://www.mlflow.org/docs/latest/python_api/mlflow.models.html#mlflow.models.infer_pip_requirements), and logs them to a `requirements.txt` file as a model artifact.

In older versions, MLflow sometimes doesn't identify all Python requirements automatically, especially if the library isn't a built-in model flavor. In these cases, you can specify additional dependencies with the `extra_pip_requirements` parameter in the `log_model` command. See an example of using the [extra\_pip\_requirements parameter](https://www.mlflow.org/docs/latest/model/dependencies.html#adding-extra-dependencies-to-an-mlflow-model).

Important

You can also overwrite the entire set of requirements with the `conda_env` and `pip_requirements` parameters, but doing so is generally discouraged because this overrides the dependencies which MLflow picks up automatically. See an example of how to use the [`pip_requirements` parameter to overwrite requirements](https://www.mlflow.org/docs/latest/model/dependencies.html).

### Customized model logging

For scenarios where more customized model logging is necessary, you can either:

- Write a [custom Python model](https://mlflow.org/docs/latest/models.html#custom-python-models). Doing so allows you to subclass `mlflow.pyfunc.PythonModel` to customize initialization and prediction. This approach works well for customization of Python-only models.
  - For a simple example, see the [add N model example](https://mlflow.org/docs/latest/models.html#example-creating-a-custom-add-n-model).
  - For a more complex example, see the custom [XGBoost model example](https://mlflow.org/docs/latest/models.html#example-saving-an-xgboost-model-in-mlflow-format).
- Write a [custom flavor](https://mlflow.org/docs/latest/models.html#custom-flavors). In this scenario, you can customize logging more than the generic `pyfunc` flavor, but doing so requires more work to implement.

### Custom Python code

You may have Python code dependencies that can't be installed using the `%pip install` command, such as one or more `.py` files.

When logging a model, you can tell MLflow that the model can find those dependencies at a specified path by using the `code_paths` parameter (or `code_path` in MLflow 2.x) in [mlflow.pyfunc.log\_model](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model). MLflow stores any files or directories passed using `code_paths` or `code_path` as artifacts along with the model in a code directory. When loading the model, MLflow adds these files or directories to the Python path. This route also works with custom Python wheel files, which can be included in the model using `code_paths` or `code_path`, just like `.py` files.

#### MLflow 3

```python
mlflow.pyfunc.log_model(
   name=name,
   code_paths=[filename.py],
   data_path=data_path,
   conda_env=conda_env,
)
```

#### MLflow 2.x

```python
mlflow.pyfunc.log_model(
   artifact_path=artifact_path,
   code_path=[filename.py],
   data_path=data_path,
   conda_env=conda_env,
)
```

### Log direct and transitive dependencies

With MLflow 3, you can choose to log direct and transitive dependencies by setting the `MLFLOW_LOCK_MODEL_DEPENDENCIES` environment variable.

```python
import os
os.environ["MLFLOW_LOCK_MODEL_DEPENDENCIES"] = "true"

# Now when you log your model, MLflow captures
# both direct and transitive dependencies

mlflow.sklearn.log_model(
    model,
    "my_model",
)
```
