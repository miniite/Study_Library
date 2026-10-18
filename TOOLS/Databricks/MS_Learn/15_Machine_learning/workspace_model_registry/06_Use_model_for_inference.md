---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/06_Use_model_for_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Use model for inference

[← Transition a model stage](<05_Transition_a_model_stage.md>) · [Control notification preferences →](<07_Control_notification_preferences.md>) · section 6/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

After a model is registered in the Workspace Model Registry, you can automatically generate a notebook to use the model for batch or streaming inference. Alternatively, you can create an endpoint to use the model for real-time serving with [Model Serving](<../model_serving/_index.md>).

In the upper-right corner of the [registered model page](#registered-model-page) or the [model version page](#model-version-page), click ![use model button](<../../_media/use_model_for_inference_87e3dc_883a7c.png>). The Configure model inference dialog appears, which allows you to configure batch, streaming, or real-time inference.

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

If you would like to change the channel used in a model's environment, you can re-register the model to the Workspace model registry with a new `conda.yaml`. You can do this by specifying the channel in the `conda_env` parameter of `log_model()`.

For more information on the `log_model()` API, see the MLflow documentation for the model flavor you are working with, for example, [log\_model for scikit-learn](https://www.mlflow.org/docs/latest/python_api/mlflow.sklearn.html#mlflow.sklearn.log_model).

For more information on `conda.yaml` files, see the [MLflow documentation](https://www.mlflow.org/docs/latest/models.html#additional-logged-files).

![Configure model inference dialog](<../../_media/configure_model_inference_7f867c_3750c7.png>)

### Configure batch inference

When you follow these steps to create a batch inference notebook, the notebook is saved in your user folder under the `Batch-Inference` folder in a folder with the model's name. You can edit the notebook as needed.

1. Click the **Batch inference** tab.
2. From the **Model version** drop-down, select the model version to use. The first two items in the drop-down are the current Production and Staging version of the model (if they exist). When you select one of these options, the notebook automatically uses the Production or Staging version as of the time it is run. You do not need to update the notebook as you continue to develop the model.
3. Click the **Browse** button next to **Input table**. The **Select input data** dialog appears. If necessary, you can change the cluster in the **Compute** drop-down.

   Note

   For Unity Catalog enabled workspaces, the **Select input data** dialog allows you to select from three levels, `<catalog-name>.<database-name>.<table-name>`.
4. Select the table containing the input data for the model, and click **Select**. The generated notebook automatically imports this data and sends it to the model. You can edit the generated notebook if the data requires any transformations before it is input to the model.
5. Predictions are saved in a folder in the directory `dbfs:/FileStore/batch-inference`. By default, predictions are saved in a folder with the same name as the model. Each run of the generated notebook writes a new file to this directory with the timestamp appended to the name. You can also choose not to include the timestamp and to overwrite the file with subsequent runs of the notebook; instructions are provided in the generated notebook.

   You can change the folder where the predictions are saved by typing a new folder name into the **Output table location** field or by clicking the folder icon to browse the directory and select a different folder.

   To save predictions to a location in Unity Catalog, you must edit the notebook. For an example notebook that shows how to train a machine-learning model that uses data in Unity Catalog and write the results back to Unity Catalog, see [Machine learning tutorial](<../scikit_learn.md>).

### Configure streaming inference using Lakeflow pipelines

When you follow these steps to create a streaming inference notebook, the notebook is saved in your user folder under the `DLT-Inference` folder in a folder with the model's name. You can edit the notebook as needed.

1. Click the **Streaming (Lakeflow pipelines)** tab.
2. From the **Model version** drop-down, select the model version to use. The first two items in the drop-down are the current Production and Staging version of the model (if they exist). When you select one of these options, the notebook automatically uses the Production or Staging version as of the time it is run. You do not need to update the notebook as you continue to develop the model.
3. Click the **Browse** button next to **Input table**. The **Select input data** dialog appears. If necessary, you can change the cluster in the **Compute** drop-down.

   Note

   For Unity Catalog enabled workspaces, the **Select input data** dialog allows you to select from three levels, `<catalog-name>.<database-name>.<table-name>`.
4. Select the table containing the input data for the model, and click **Select**. The generated notebook creates a data transform that uses the input table as a source and integrates the MLflow [PySpark inference UDF](https://mlflow.org/docs/latest/models.html#export-a-python-function-model-as-an-apache-spark-udf) to perform model predictions. You can edit the generated notebook if the data requires any additional transformations before or after the model is applied.
5. Provide the output Lakeflow pipeline name. The notebook creates a live table with the given name and uses it to store the model predictions. You can modify the generated notebook to customize the target dataset as needed - for example: define a streaming live table as output, add schema information or data quality constraints.
6. You can then either create a new pipeline with this notebook or add it to an existing pipeline as an additional notebook library.

### Configure real-time inference

[Model Serving](<../model_serving/_index.md>) exposes your MLflow machine learning models as scalable REST API endpoints. To create a Model Serving endpoint, see [Create custom model serving endpoints](<../create_manage_serving_endpoints/_index.md>).

### Provide feedback

This feature is in preview, and we would love to get your feedback. To provide feedback, click `Provide Feedback` in the Configure model inference dialog.

## Compare model versions

You can compare model versions in the Workspace Model Registry.

1. On the [registered model page](#registered-model-page), select two or more model versions by clicking in the checkbox to the left of the model version.
2. Click **Compare**.
3. The Comparing `<N>` Versions screen appears, showing a table that compares the parameters, schema, and metrics of the selected model versions. At the bottom of the screen, you can select the type of plot (scatter, contour, or parallel coordinates) and the parameters or metrics to plot.
