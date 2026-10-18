---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_timeouts/03_Client_side_timeouts_MLflow_config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug model serving timeouts - Client-side timeouts: MLflow configuration

[← Server-side timeouts](<02_Server_side_timeouts.md>) · [Client-side timeouts: Third party client APIs →](<04_Client_side_timeouts_Third_party_c.md>) · section 3/5 of [Debug model serving timeouts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about the different types of model serving timeouts that might occur when using Model Serving and how to debug them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Client-side timeouts typically return error messages that say ***"timed out"*** or **4xx Bad Request**. Common causes of these timeouts are from MLflow environment variables configurations. The following are the most common MLflow environment variables for timeouts. For the full list of timeout variables, see the [mlflow.environment\_variables documentation](https://mlflow.org/docs/latest/python_api/mlflow.environment_variables.html).

- **MLFLOW\_HTTP\_REQUEST\_TIMEOUT**: Specifies the timeout in seconds for MLflow HTTP requests. Default timeout 120 seconds.
- **MLFLOW\_HTTP\_REQUEST\_MAX\_RETRIES**: Specifies the maximum number of retries with exponential backoff for MLflow HTTP requests. Default is 7 seconds.

Note

The HTTP request timeouts on the client-side are set to 120 seconds, which differs from the server-side's default timeout of 597 seconds for CPU and GPU serving endpoints. Adjust the MLflow environment variables accordingly if you expect your workload to exceed the 120-second client side timeout.

Do either of the following to determine if a timeout is caused by an MLflow environment variable configuration:

- Test the model locally using sample inputs, like in a notebook, to confirm that it works as expected before you register the model and deploy it.
  - Examine the time it takes to process the requests.
    - If requests take longer than the default timeouts for MLflow environment variables or you get a ***"timed out"*** message in the notebook.
      Example ***"timed out"*** message:
    - `Timed out while evaluating the model. Verify that the model evaluates within the timeout.`
- Test the model serving endpoint using POST requests.
  - Check the **Service Logs** for your endpoint or the inference tables if you enabled them.
    - For inference table schema details, see [Inference table schema for AI Gateway (legacy)](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).

### Configure MLflow environment variables

Configure MLflow environment variables using the Serving UI or programmatically using Python.

#### Serving UI

You can configure environment variables for a model deployment

1. Select the endpoint that you want to configure an environment variable for.
2. On the endpoint's page, select **Edit** on the top right.
3. In **"Entity Details"**, expand **Advanced configuration** to add the relevant MLflow timeout environment variable.

See [Add plain text environment variables](<../store_env_variable_model_serving/_index.md>).

#### Python

You can programmatically set up a model serving endpoint and include adjusted MLflow environment variables using Python. The following example adjusts the maximum timeout to 300 seconds and the maximum number of retries to three.

For further details about the payload to set this up, see the [Databricks API page](https://docs.databricks.com/api/workspace/servingendpoints/create#ai_gateway).

```python
import mlflow.deployments

# Get the deployment client
client = mlflow.deployments.get_deploy_client("databricks")

# Define the configuration with environment variables
config = {
   "served_entities": [
       {
           "name": "sklearn_example-1",
           "entity_name": "catalog.schema.model_name",
           "entity_version": "1",
           "workload_size": "Small",
           "workload_type": "CPU",
           "scale_to_zero_enabled": True,
           "environment_vars": {
               "MLFLOW_HTTP_REQUEST_MAX_RETRIES": 3,
               "MLFLOW_HTTP_REQUEST_TIMEOUT": 300
           }
       },
   ],
   "traffic_config": {
       "routes": [
           {
               "served_model_name": "model_name-1",
               "traffic_percentage": 100
           }
       ]
   }
}

# Create the endpoint with the specified configuration
endpoint = client.create_endpoint(
   name="model_name-1",
   config=config
)
```
