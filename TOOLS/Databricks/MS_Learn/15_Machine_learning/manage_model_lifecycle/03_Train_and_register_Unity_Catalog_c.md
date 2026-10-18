---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/03_Train_and_register_Unity_Catalog_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Train and register Unity Catalog-compatible models

[← Install and configure MLflow client for Unity Catalog](<02_Install_and_configure_MLflow_clien.md>) · [Use model aliases →](<04_Use_model_aliases.md>) · section 3/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Permissions required**:

- To create a new registered model, you need the `CREATE MODEL` and `USE SCHEMA` privileges on the enclosing schema, and `USE CATALOG` privilege on the enclosing catalog.
- To create new model versions under a registered model, you must be the owner of the registered model, or have the [`CREATE MODEL VERSION`](<../../27_Unity_Catalog/privileges_reference/_index.md>) privilege on it plus `USE SCHEMA` and `USE CATALOG` privileges on the schema and catalog containing the model.

If you run into authorization issues when trying to register a model, try setting the environment variable `MLFLOW_USE_DATABRICKS_SDK_MODEL_ARTIFACTS_REPO_FOR_UC` to `True`. This approach cannot be used for models shared with OpenSharing that use default storage. See [Requirements](#requirements).

New ML model versions in UC must have a [model signature](https://mlflow.org/docs/latest/ml/model/signatures/). If you're not already logging MLflow models with signatures in your model training workloads, you can either:

- Use [Databricks autologging](<../databricks_autologging/_index.md>), which automatically logs models with signatures for many popular ML frameworks. See supported frameworks in the [MLflow docs](https://mlflow.org/docs/latest/ml/tracking/autolog/).
- With MLflow 2.5.0 and above, you can specify an input example in your `mlflow.<flavor>.log_model` call, and the model signature is automatically inferred. For further information, refer to [the MLflow documentation](https://mlflow.org/docs/latest/ml/model/#model-signatures-and-input-examples).

Then, pass the three-level name of the model to MLflow APIs, in the form `<catalog>.<schema>.<model>`.

Model versions that do not have signatures have certain limitations. For a list of these limitations, and to add or update a signature for an existing model version, see  [Add or update a signature for an existing model version](#add-signature).

The examples in this section create and access models in the `ml_team` schema under the `prod` catalog.

The model training examples in this section create a new model version and register it in the `prod` catalog. Using the `prod` catalog doesn't necessarily mean that the model version serves production traffic. The model version's enclosing catalog, schema, and registered model reflect its environment (`prod`) and associated governance rules (for example, privileges can be set up so that only admins can delete from the `prod` catalog), but not its deployment status. To manage the deployment status, use [model aliases](#uc-model-aliases).

### Register a model to Unity Catalog using autologging

To register a model, use MLflow Client API `register_model()` method. See [mlflow.register\_model](https://mlflow.org/docs/latest/python_api/mlflow.html?highlight=register_model#mlflow.register_model).

#### MLflow 3

```python
from sklearn import datasets
from sklearn.ensemble import RandomForestClassifier

# Train a sklearn model on the iris dataset
X, y = datasets.load_iris(return_X_y=True, as_frame=True)
clf = RandomForestClassifier(max_depth=7)
clf.fit(X, y)

# Note that the UC model name follows the pattern
# <catalog_name>.<schema_name>.<model_name>, corresponding to
# the catalog, schema, and registered model name
# in Unity Catalog under which to create the version
# The registered model will be created if it doesn't already exist,
# and the model version will contain all parameters and metrics
# logged with the corresponding MLflow Logged Model.
logged_model = mlflow.last_logged_model()
mlflow.register_model(logged_model.model_uri, "prod.ml_team.iris_model")
```

#### MLflow 2.x

```python
from sklearn import datasets
from sklearn.ensemble import RandomForestClassifier

# Train a sklearn model on the iris dataset
X, y = datasets.load_iris(return_X_y=True, as_frame=True)
clf = RandomForestClassifier(max_depth=7)
clf.fit(X, y)

# Note that the UC model name follows the pattern
# <catalog_name>.<schema_name>.<model_name>, corresponding to
# the catalog, schema, and registered model name
# in Unity Catalog under which to create the version
# The registered model will be created if it doesn't already exist
autolog_run = mlflow.last_active_run()
model_uri = "runs:/{}/model".format(autolog_run.info.run_id)
mlflow.register_model(model_uri, "prod.ml_team.iris_model")
```

### Register a model using the API

#### MLflow 3

```python
mlflow.register_model(
  "models:/<model_id>", "prod.ml_team.iris_model"
)
```

#### MLflow 2.x

```python
mlflow.register_model(
  "runs:/<run_id>/model", "prod.ml_team.iris_model"
)
```

### Register a model to Unity Catalog with automatically inferred signature

Support for automatically inferred signatures is available in MLflow version 2.5.0 and above, and is supported in Databricks Runtime 11.3 LTS ML and above. To use automatically inferred signatures, use the following code to install the latest MLflow Python client in your notebook:

```
%pip install --upgrade "mlflow-skinny[databricks]"
dbutils.library.restartPython()
```

The following code shows an example of an automatically inferred signature. Note that using `registered_model_name` in the `log_model()` call registers the model to Unity Catalog, so you must provide the full three-level name of the model in the format `<catalog>.<schema>.<model>`.

#### MLflow 3

```python
from sklearn import datasets
from sklearn.ensemble import RandomForestClassifier

with mlflow.start_run():
    # Train a sklearn model on the iris dataset
    X, y = datasets.load_iris(return_X_y=True, as_frame=True)
    clf = RandomForestClassifier(max_depth=7)
    clf.fit(X, y)
    # Take the first row of the training dataset as the model input example.
    input_example = X.iloc[[0]]
    # Log the model and register it as a new version in UC.
    mlflow.sklearn.log_model(
        sk_model=clf,
        name="model",
        # The signature is automatically inferred from the input example and its predicted output.
        input_example=input_example,
        # Use three-level name to register model in Unity Catalog.
        registered_model_name="prod.ml_team.iris_model",
    )
```

#### MLflow 2.x

```python
from sklearn import datasets
from sklearn.ensemble import RandomForestClassifier

with mlflow.start_run():
    # Train a sklearn model on the iris dataset
    X, y = datasets.load_iris(return_X_y=True, as_frame=True)
    clf = RandomForestClassifier(max_depth=7)
    clf.fit(X, y)
    # Take the first row of the training dataset as the model input example.
    input_example = X.iloc[[0]]
    # Log the model and register it as a new version in UC.
    mlflow.sklearn.log_model(
        sk_model=clf,
        artifact_path="model",
        # The signature is automatically inferred from the input example and its predicted output.
        input_example=input_example,
        # Use three-level name to register model in Unity Catalog.
        registered_model_name="prod.ml_team.iris_model",
    )
```

### Register a model using the UI

Follow these steps:

1. From the experiment run page, click **Register model** in the upper-right corner of the UI.
2. In the dialog, select **Unity Catalog**, and select a destination model from the drop down list.

   ![Register model version dialog with dropdown menu](<../../_media/uc_register_model_dialog_e5cd3f_966bf5.png>)
3. Click **Register**.

   ![Register model version dialog with button](<../../_media/uc_register_model_button_59517d_b4d9c9.png>)

Registering a model can take time. To monitor progress, navigate to the destination model in Unity Catalog and refresh periodically.

### Add or update a signature for an existing model version

Model versions that do not have signatures have the following limitations:

- If a signature is provided, model inputs are checked at inference and an error is reported if the inputs do not match the signature. Without a signature, there is no automatic input enforcement, and models need to be able to handle unexpected inputs.
- Using a model version with [AI functions](<../../13_Develop_agents/ai_functions/_index.md>) requires providing a schema in the function call.
- Using a model version with [Model Serving](<../model_serving/_index.md>) does not auto-generate input examples.

To add or update a model version signature, see the [MLflow documentation](https://mlflow.org/docs/latest/ml/model/signatures/).
