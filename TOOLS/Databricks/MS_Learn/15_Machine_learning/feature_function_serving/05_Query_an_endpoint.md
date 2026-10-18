---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving/05_Query_an_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables - Query an endpoint

[← Create an endpoint](<04_Create_an_endpoint.md>) · [Update an endpoint →](<06_Update_an_endpoint.md>) · section 5/8 of [Serve feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the REST API, the MLflow Deployments SDK, or the Serving UI to query an endpoint.

The following code shows how to set up credentials and create the client when using the MLflow Deployments SDK.

```
  # Set up credentials
  export DATABRICKS_HOST=...
  export DATABRICKS_TOKEN=...
```

```python
  # Set up the client
  import mlflow.deployments

  client = mlflow.deployments.get_deploy_client("databricks")
```

Note

As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).

### Query an endpoint using APIs

This section includes examples of querying an endpoint using the REST API or the MLflow Deployments SDK.

#### MLflow Deployments SDK

Important

The following example uses the `predict()` API from the [MLflow Deployments SDK](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html#mlflow.deployments.DatabricksDeploymentClient.predict). This API is [Experimental](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and the API definition might change.

```python
import mlflow.deployments

client = mlflow.deployments.get_deploy_client("databricks")
response = client.predict(
    endpoint="test-feature-endpoint",
    inputs={
        "dataframe_records": [
            {"user_id": 1, "ytd_spend": 598},
            {"user_id": 2, "ytd_spend": 280},
        ]
    },
)
```

#### REST API

```bash
curl -X POST -u token:$DATABRICKS_API_TOKEN $ENDPOINT_INVOCATION_URL \
  -H 'Content-Type: application/json' \
  -d '{"dataframe_records": [
          {"user_id": 1, "ytd_spend": 598},
          {"user_id": 2, "ytd_spend": 280}
      ]}'
```

### Query an endpoint using the UI

You can query a serving endpoint directly from the Serving UI. The UI includes generated code examples that you can use to query the endpoint.

1. In the left sidebar of the Azure Databricks workspace, click **Serving**.
2. Click the endpoint you want to query.
3. In the upper-right of the screen, click **Query endpoint**.

   ![query endpoint button](<../../_media/query_endpoint_button_602798_a7064d.png>)
4. In the **Request** box, type the request body in JSON format.
5. Click **Send request**.

```json
// Example of a request body.
{
  "dataframe_records": [
    { "user_id": 1, "ytd_spend": 598 },
    { "user_id": 2, "ytd_spend": 280 }
  ]
}
```

The **Query endpoint** dialog includes generated example code in curl, Python, and SQL. Click the tabs to view and copy the example code.

![query endpoint dialog](<../../_media/query_endpoint_dialog_158769_7762be.png>)

To copy the code, click the copy icon in the upper-right of the text box.

![copy button in query endpoint dialog](<../../_media/query_endpoint_dialog_with_code_808bf5_b7e784.png>)
