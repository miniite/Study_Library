---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Requirements

[← overview](<_index.md>) · [Install and configure MLflow client for Unity Catalog →](<02_Install_and_configure_MLflow_clien.md>) · section 1/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Unity Catalog must be enabled in your workspace. See [Get started using Unity Catalog](<../../27_Unity_Catalog/get_started.md>) to create a Unity Catalog Metastore, enable it in a workspace, and create a catalog. If Unity Catalog is not enabled, use the [workspace model registry](<../workspace_model_registry/_index.md>).
- You must use a compute resource that has access to Unity Catalog. For ML workloads, this means that the compute's access mode must be **Dedicated** (formerly single user). For more information, see [Access modes](<../../18_Compute/configure/_index.md>). With Databricks Runtime 15.4 LTS ML and above, you can also use [dedicated group access mode](<../../18_Compute/group_access.md>).
- To create new registered models, you need the following privileges:

  - `USE SCHEMA` and `USE CATALOG` privileges on the schema and its enclosing catalog.
  - `CREATE MODEL` or `CREATE FUNCTION` privilege on the schema. To grant privileges, use the Catalog Explorer UI or the [SQL GRANT command](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-grant):

  ```sql
  GRANT CREATE MODEL ON SCHEMA <schema-name> TO <principal>
  ```
- If you run into authorization issues when trying to register a model, try setting the environment variable `MLFLOW_USE_DATABRICKS_SDK_MODEL_ARTIFACTS_REPO_FOR_UC` to `True`. Include a cell in your notebook with the following code:

  ```python
  import os
  os.environ['MLFLOW_USE_DATABRICKS_SDK_MODEL_ARTIFACTS_REPO_FOR_UC'] = 'True'
  ```

  This approach cannot be used for models shared with OpenSharing that use default storage.

Note

Your workspace must be attached to a Unity Catalog metastore that supports privilege inheritance. This is true for all metastores created after August 25, 2022. If running on an older metastore, [follow docs](https://learn.microsoft.com/en-us/azure/databricks/archive/unity-catalog/upgrade-privilege-model) to upgrade.
