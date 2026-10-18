---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/13_Promote_a_model_across_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Promote a model across environments

[← Add a description (comments) to a model or model version](<12_Add_a_description_comments_to_a_mo.md>) · [Limitations →](<14_Limitations.md>) · section 13/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends that you deploy ML pipelines as code. This eliminates the need to promote models across environments, as all production models can be produced through automated training workflows in a production environment.

However, in some cases, it may be too expensive to retrain models across environments. Instead, you can copy model versions across registered models in Unity Catalog to promote them across environments.

You need the following privileges to execute the example code below:

- `USE CATALOG` on the `staging` and `prod` catalogs.
- `USE SCHEMA` on the `staging.ml_team` and `prod.ml_team` schemas.
- `EXECUTE` on `staging.ml_team.fraud_detection`.

In addition, you need either ownership of the destination model `prod.ml_team.fraud_detection` or the [`CREATE MODEL VERSION`](<../../27_Unity_Catalog/privileges_reference/_index.md>) privilege on it.

The following code snippet uses the `copy_model_version` [MLflow Client API](https://mlflow.org/docs/latest/python_api/mlflow.client.html#mlflow.client.MlflowClient.copy_model_version), available in MLflow version 2.8.0 and above.

```python
import mlflow
mlflow.set_registry_uri("databricks-uc")

client = mlflow.tracking.MlflowClient()
src_model_name = "staging.ml_team.fraud_detection"
src_model_version = "1"
src_model_uri = f"models:/{src_model_name}/{src_model_version}"
dst_model_name = "prod.ml_team.fraud_detection"
copied_model_version = client.copy_model_version(src_model_uri, dst_model_name)
```

After the model version is in the production environment, you can perform any necessary pre-deployment validation. Then, you can mark the model version for deployment [using aliases](#uc-model-aliases).

```python
client = mlflow.tracking.MlflowClient()
client.set_registered_model_alias(name="prod.ml_team.fraud_detection", alias="Champion", version=copied_model_version.version)
```

In the example above, only users who can read from the `staging.ml_team.fraud_detection` registered model and write to the `prod.ml_team.fraud_detection` registered model can promote staging models to the production environment. The same users can also use aliases to manage which model versions are deployed within the production environment. You don't need to configure any other rules or policies to govern model promotion and deployment.

You can customize this flow to promote the model version across multiple environments that match your setup, such as `dev`, `qa`, and `prod`. Access control is enforced as configured in each environment.

## Example notebook

This example notebook illustrates how to use Models in Unity Catalog APIs to manage models in Unity Catalog, including registering models and model versions, adding descriptions, loading and deploying models, using model aliases, and deleting models and model versions.

### MLflow 3

#### Models in Unity Catalog example notebook for MLflow 3

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/models-in-uc-example-mlflow-3.html)

### MLflow 2.x

#### Models in Unity Catalog example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/models-in-uc-example.html)
