---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/02_Install_and_configure_MLflow_clien"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - Install and configure MLflow client for Unity Catalog

[← Requirements](<01_Requirements.md>) · [Train and register Unity Catalog-compatible models →](<03_Train_and_register_Unity_Catalog_c.md>) · section 2/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section includes instructions for installing and configuring the MLflow client for Unity Catalog.

### Install MLflow Python client

Support for models in Unity Catalog is included in Databricks Runtime 13.2 ML and above (Databricks Runtime 15.0 ML and above in Azure China).

You can also use models in Unity Catalog on Databricks Runtime 11.3 LTS and above by installing the latest version of the MLflow Python client in your notebook, using the following code.

```
%pip install --upgrade "mlflow-skinny[databricks]"
dbutils.library.restartPython()
```

### Configure MLflow client to access models in Unity Catalog

If your workspace's [default catalog](<../../06_Data_guides/default.md>) is in Unity Catalog (rather than `hive_metastore`), and you are either running a cluster using Databricks Runtime 13.3 LTS or above (Databricks Runtime 15.0 or above in Azure China regions) or using [MLflow 3](<../mlflow_3_install/_index.md>), models are automatically created in and loaded from the default catalog.

For other workspaces, the MLflow Python client creates models in the Databricks workspace model registry. To upgrade to models in Unity Catalog, use the following code in your notebooks to configure the MLflow client:

```python
import mlflow
mlflow.set_registry_uri("databricks-uc")
```

For a small number of workspaces where both the default catalog was configured to a catalog in Unity Catalog prior to January 2024 and the workspace model registry was used prior to January 2024, you must manually set the default catalog to Unity Catalog using the command shown above.
