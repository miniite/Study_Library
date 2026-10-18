---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_intro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-intro"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Deploy and query a custom model

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-intro)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn the overview and basic steps for performing model serving on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-intro](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-intro); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides the basic steps for deploying and querying a custom model, that is a traditional ML model, using Model Serving. The model must be registered in Unity Catalog or in the workspace model registry.

To learn about serving and deploying AI models instead, see the following articles:

- [External Models](<external_models_tutorial/_index.md>)
- [Foundation Model API](<../12_Unity_Gateway/score_foundation_models/_index.md>)

## Step 1: Log the model

There are different ways to log your model for model serving:

| Logging technique | Description |
| --- | --- |
| Autologging | This is automatically turned on when you use Databricks Runtime for machine learning. It's the easiest way but gives you less control. |
| Logging using MLflow's built-in flavors | You can manually log the model with [MLflow's built-in model flavors](https://mlflow.org/docs/latest/models.html#built-in-model-flavors). |
| Custom logging with `pyfunc` | Use this if you have a custom model or if you need extra steps before or after inference. |

The following example shows how to log your MLflow model using the `transformer` flavor and specify parameters you need for your model.

```python
with mlflow.start_run():
    model_info = mlflow.transformers.log_model(
        transformers_model=text_generation_pipeline,
        artifact_path="my_sentence_generator",
        inference_config=inference_config,
        registered_model_name='gpt2',
        input_example=input_example,
        signature=signature
    )
```

After your model is logged be sure to check that your model is registered in either [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) or the MLflow [Model Registry](<manage_model_lifecycle/_index.md>).

## Step 2: Create endpoint using the Serving UI

After your registered model is logged and you are ready to serve it, you can create a model serving endpoint using the **Serving** UI.

1. Click **Serving** in the sidebar to display the **Serving** UI.
2. Click **Create serving endpoint**.

   ![Model serving pane in Databricks UI](<../_media/serving_pane_22b8a7_e1d196.png>)
3. In the **Name** field, provide a name for your endpoint.
4. In the **Served entities** section

   1. Click into the **Entity** field to open the **Select served entity** form.
   2. Select the type of model you want to serve. The form dynamically updates based on your selection.
   3. Select which model and model version you want to serve.
   4. Select the percentage of traffic to route to your served model.
   5. Select what size compute to use.
   6. Under **Compute Scale-out**, select the size of the compute scale out that corresponds with the number of requests this served model can process at the same time. This number should be roughly equal to QPS x model execution time.
      1. Available sizes are **Small** for 0-4 requests, **Medium** 8-16 requests, and **Large** for 16-64 requests.
   7. Specify if the endpoint should scale to zero when not in use.
5. Click **Create**. The **Serving endpoints** page appears with **Serving endpoint state** shown as Not Ready.

   ![Create a model serving endpoint](<../_media/create_endpoint_bc3906_36571e.png>)

If you prefer to create an endpoint programmatically with the Databricks Serving API, see [Create custom model serving endpoints](<create_manage_serving_endpoints/_index.md>).

## Step 3: Query the endpoint

The easiest and fastest way to test and send scoring requests to your served model is to use the **Serving** UI.

1. From the **Serving endpoint** page, select **Query endpoint**.
2. Insert the model input data in JSON format and click **Send Request**. If the model has been logged with an input example, click **Show Example** to load the input example.

   ```python
      {
      "inputs" : ["Hello, I'm a language model,"],
      "params" : {"max_new_tokens": 10, "temperature": 1}
      }
   ```

To send scoring requests, construct a JSON with one of the supported keys and a JSON object corresponding to the input format. See [Query serving endpoints for custom models](<score_custom_model_endpoints/_index.md>) for supported formats and guidance on how to send scoring requests using the API.

If you plan to access your serving endpoint outside of the Azure Databricks Serving UI, you need a `DATABRICKS_API_TOKEN`.

Important

As a security best practice for production scenarios, Databricks recommends that you use [machine-to-machine OAuth tokens](<../23_Developers/oauth_m2m/_index.md>) for authentication during production.

For testing and development, Databricks recommends using a personal access token belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Example notebooks

See the following notebook for serving a MLflow `transformers` model with Model Serving.

#### Deploy a Hugging Face transformers model notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/deploy-transformers-model-serving-azure.html)

See the following notebook for serving a MLflow `pyfunc` model with Model Serving. For additional details on customizing your model deployments, see [Deploy Python code with Model Serving](<deploy_custom_python_code.md>).

#### Deploy a MLflow pyfunc model notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/deploy-mlflow-pyfunc-model-serving-azure.html)
