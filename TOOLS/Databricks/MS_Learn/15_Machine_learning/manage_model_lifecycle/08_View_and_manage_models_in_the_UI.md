---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_model_lifecycle/08_View_and_manage_models_in_the_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle in Unity Catalog - View and manage models in the UI

[← Control access to models](<07_Control_access_to_models.md>) · [Copy a model version →](<09_Copy_a_model_version.md>) · section 8/14 of [Manage model lifecycle in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/14)** - Learn how to manage the lifecycle of MLflow Models in Unity Catalog. Learn how to migrate workflows and models in the Workspace Model Registry to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Permissions required**: To view a registered model and its model versions in the UI, you need `EXECUTE` privilege on the registered model,
plus `USE SCHEMA` and `USE CATALOG` privileges on the schema and catalog containing the model

You can view and manage registered models and model versions in Unity Catalog using Catalog Explorer.

### View model information

To view models in Catalog Explorer:

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. Select a compute resource from the drop-down list at the top right.
3. In the Catalog Explorer tree at the left, open a catalog and select a schema.
4. If the schema contains any models, they appear in the tree under **Models**, as shown.

   ![Section of catalog explorer tree showing models.](<../../_media/models_in_catalog_explorer_tree_8e94d8_e9e1ad.png>)
5. Click a model to see more information. The model details page shows a list of model versions with additional information.

   ![model details page](<../../_media/registered_model_c0c8b1_1abdd1.png>)

### Set model aliases

To set a model alias using the UI:

1. On the model details page, hover over the row for the model version to which you want to add an alias. The **Add alias** button appears.
2. Click **Add alias**.
3. Enter an alias or select one from the drop-down menu. You can add multiple aliases in the dialog.
4. Click **Save aliases**.



To remove an alias:

1. Hover over the row for the model version and click the pencil icon next to the alias.
2. In the dialog, click the `X` next to the alias that you want to remove.
3. Click **Save aliases**.



### View model version information and model lineage

To view more information about a model version, click its name in the list of models. The model version page appears. This page includes a link to the MLflow source run that created the version. In [MLflow 3](<../mlflow_3_install/_index.md>), you can also view all parameters and metrics logged with the corresponding MLflow Logged Model.

#### MLflow 3

![MLflow 3 model version page](<../../_media/mlflow3_model_version_page_194c0c_a6eaff.png>)

#### MLflow 2.x

![MLflow 2.x model version page](<../../_media/model_version_1e62a5_d3fd78.png>)

From this page, you can view the lineage of the model as follows:

1. Select the **Lineage** tab. The left sidebar shows components that were logged with the model.

   ![Lineage tab on model page in Catalog Explorer](<../../_media/model_page_lineage_tab_3fe9b7_df9c6c.png>)
2. Click **See lineage graph**. The lineage graph appears. For details about exploring the lineage graph, see [Capture and explore lineage](<../../27_Unity_Catalog/data_lineage/_index.md>).

   ![lineage screen](<../../_media/lineage_graph_f7fa0c_21fee5.png>)
3. To close the lineage graph, click ![close button for lineage graph](<../../_media/close_lineage_graph_561f14_f6d27e.png>) in the upper-right corner.

## Rename a model

**Permissions required**: Owner of the registered model, `CREATE MODEL` privilege on the schema containing the registered model, and `USE SCHEMA` and `USE CATALOG` privileges on the schema and catalog containing the model.

To rename a registered model, use the MLflow Client API `rename_registered_model()` method, where `<full-model-name>` is the full 3-level name of the model and `<new-model-name>` is the model name without the catalog or schema.

```python
client=MlflowClient()
client.rename_registered_model("<full-model-name>", "<new-model-name>")
```

For example, the following code changes the name of the model `hello_world` to `hello`.

```python
client=MlflowClient()
client.rename_registered_model("docs.models.hello_world", "hello")
```
