---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/score_custom_model_endpoints/02_Querying_methods_and_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query serving endpoints for custom models - Querying methods and examples

[← Requirements](<01_Requirements.md>) · [Supported scoring formats →](<03_Supported_scoring_formats.md>) · section 2/3 of [Query serving endpoints for custom models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to format scoring requests for a served custom model and how to send those requests to the endpoint that serves your model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-custom-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model Serving provides the following options for sending scoring requests to served models:

| Method | Details |
| --- | --- |
| Serving UI | Select **Query endpoint** from the **Serving endpoint** page in your Databricks workspace. Insert JSON format model input data and click **Send Request**. If the model has an input example logged, use **Show Example** to load it. |
| SQL function | Invoke model inference directly from SQL using the `ai_query` SQL function. See [`ai_query` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query). |
| REST API | Call and query the model using the REST API. See [POST /serving-endpoints/{name}/invocations](https://docs.databricks.com/api/workspace/servingendpoints/query) for details. For scoring requests to endpoints serving multiple models, see [Query individual models behind an endpoint](<../serve_multiple_models_to_serving_endpoint.md#query>). |
| MLflow Deployments SDK | Use MLflow Deployments SDK's [predict()](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html#mlflow.deployments.DatabricksDeploymentClient.predict) function to query the model. |

### Pandas DataFrame scoring example

The following example assumes a `ENDPOINT_INVOCATION_URL` like `https://<databricks-instance>/serving-endpoints/<endpoint-name>/invocations`, where `<databricks-instance>` is the [name of your Databricks instance](<../../05_Workspace_UI/workspace_details.md#workspace-instance-names-urls-and-ids>), and a [Databricks REST API token](#required) called `DATABRICKS_API_TOKEN`.

See [Supported scoring formats](#formats).

#### REST API

Score a model accepting dataframe split input format.

```bash
curl -X POST -u token:$DATABRICKS_API_TOKEN $ENDPOINT_INVOCATION_URL \
  -H 'Content-Type: application/json' \
  -d '{"dataframe_split": [{
    "columns": ["sepal length (cm)", "sepal width (cm)", "petal length (cm)", "petal width (cm)"],
    "data": [[5.1, 3.5, 1.4, 0.2], [4.9, 3.0, 1.4, 0.2]]
    }]
  }'
```

Score a model accepting tensor inputs. Tensor inputs should be formatted as described in [TensorFlow Serving's API documentation](https://www.tensorflow.org/tfx/serving/api_rest#request_format_2).

```bash
curl -X POST -u token:$DATABRICKS_API_TOKEN $ENDPOINT_INVOCATION_URL \
  -H 'Content-Type: application/json' \
  -d '{"inputs": [[5.1, 3.5, 1.4, 0.2]]}'
```

#### MLflow Deployments SDK

Important

The following example uses the `predict()` API from the [MLflow Deployments SDK](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html#mlflow.deployments.DatabricksDeploymentClient.predict).

```python
import os
import mlflow.deployments

os.environ["DATABRICKS_HOST"] = "https://<workspace_host>.databricks.com"
os.environ["DATABRICKS_TOKEN"] = "dapi-your-databricks-token"

client = mlflow.deployments.get_deploy_client("databricks")

response = client.predict(
            endpoint="test-model-endpoint",
            inputs={"dataframe_split": {
                    "index": [0, 1],
                    "columns": ["sepal length (cm)", "sepal width (cm)", "petal length (cm)", "petal width (cm)"],
                    "data": [[5.1, 3.5, 1.4, 0.2], [4.9, 3.0, 1.4, 0.2]]
                    }
                }
          )
```

#### PowerBI

You can score a dataset in Power BI Desktop using the following steps:

1. Open dataset you want to score.
2. Go to Transform Data.
3. Right-click in the left panel and select **Create New Query**.
4. Go to **View > Advanced Editor**.
5. Replace the query body with the code snippet below, after filling in an appropriate `DATABRICKS_API_TOKEN` and `ENDPOINT_INVOCATION_URL`.

   ```
   (dataset as table ) as table =>
   let
     call_predict = (dataset as table ) as list =>
     let
       apiToken = DATABRICKS_API_TOKEN,
       modelUri = ENDPOINT_INVOCATION_URL,
       responseList = Json.Document(Web.Contents(modelUri,
         [
           Headers = [
             #"Content-Type" = "application/json",
             #"Authorization" = Text.Format("Bearer #{0}", {apiToken})
           ],
           Content = {"dataframe_records": Json.FromValue(dataset)}
         ]
       ))
     in
       responseList,
     predictionList = List.Combine(List.Transform(Table.Split(dataset, 256), (x) => call_predict(x))),
     predictionsTable = Table.FromList(predictionList, (x) => {x}, {"Prediction"}),
     datasetWithPrediction = Table.Join(
       Table.AddIndexColumn(predictionsTable, "index"), "index",
       Table.AddIndexColumn(dataset, "index"), "index")
   in
     datasetWithPrediction
   ```
6. Name the query with your desired model name.
7. Open the advanced query editor for your dataset and apply the model function.

### Tensor input example

The following example scores a model accepting tensor inputs. Tensor inputs should be formatted as described in [TensorFlow Serving's API docs](https://www.tensorflow.org/tfx/serving/api_rest#request_format_2). This example assumes a `ENDPOINT_INVOCATION_URL` like `https://<databricks-instance>/serving-endpoints/<endpoint-name>/invocations`, where `<databricks-instance>` is the [name of your Databricks instance](<../../05_Workspace_UI/workspace_details.md#workspace-instance-names-urls-and-ids>), and a [Databricks REST API token](#required) called `DATABRICKS_API_TOKEN`.

```bash
curl -X POST -u token:$DATABRICKS_API_TOKEN $ENDPOINT_INVOCATION_URL \
    -H 'Content-Type: application/json' \
    -d '{"inputs": [[5.1, 3.5, 1.4, 0.2]]}'
```
