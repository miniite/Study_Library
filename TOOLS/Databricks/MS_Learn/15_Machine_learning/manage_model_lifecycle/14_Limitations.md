---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/14_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Limitations

[← Promote a model across environments](<13_Promote_a_model_across_environment.md>) · [overview ↑](<_index.md>) · section 14/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Stages are not supported for models in Unity Catalog. Databricks recommends using the three-level namespace in Unity Catalog to express the environment a model is in, and using aliases to promote models for deployment. See [Promote a model across environments](#promote) for details.
- Webhooks are not supported for models in Unity Catalog. See suggested alternatives in [the upgrade guide](<../upgrade_workflows.md#manual-approval>).
- Some search API fields and operators are not supported for models in Unity Catalog. This can be mitigated by calling the search APIs using supported filters and scanning the results. Following are some examples:
  - The `order_by` parameter is not supported in the [search\_model\_versions](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=search_model_versions#mlflow.search_model_versions) or [search\_registered\_models](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=search_registered_models#mlflow.search_registered_models) client APIs.
  - Tag-based filters (`tags.mykey = 'myvalue'`) are not supported for `search_model_versions` or `search_registered_models`.
  - Operators other than exact equality (for example, `LIKE`, `ILIKE`, `!=`) are not supported for `search_model_versions` or `search_registered_models`.
  - Searching registered models by name (for example, `search_registered_models(filter_string="name='main.default.mymodel'")` is not supported. To fetch a particular registered model by name, use [get\_registered\_model](https://mlflow.org/docs/latest/python_api/mlflow.client.html#mlflow.client.MlflowClient.get_registered_model).
- Email notifications and comment discussion threads on registered models and model versions are not supported in Unity Catalog.
- The activity log is not supported for models in Unity Catalog. To track activity on models in Unity Catalog, use [audit logs](<../../25_Administration/audit_logs_05dc40/_index.md>).
- `search_registered_models` might return stale results for models shared through OpenSharing. To ensure the most recent results, use the Databricks CLI or [SDK](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/catalog/registered_models.html#databricks.sdk.service.catalog.RegisteredModelsAPI.list) to list the models in a schema.
