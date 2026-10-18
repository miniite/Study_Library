---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/store_env_variable_model_serving/03_Add_secrets_based_environment_vari"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/store-env-variable-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure access to resources from model serving endpoints - Add secrets-based environment variables

[← Log feature lookup DataFrames to inference tables](<02_Log_feature_lookup_DataFrames_to_i.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure access to resources from model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to configure access to external and private resources from model serving endpoints with secret-based environment variables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/store-env-variable-model-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/store-env-variable-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can securely store credentials using Databricks secrets and reference those secrets in model serving using a secrets-based environment variables. This allows credentials to be fetched from model serving endpoints at serving time.

For example, you can pass credentials to call OpenAI and other external model endpoints or access external data storage locations directly from model serving.

Databricks recommends this feature for deploying [OpenAI](https://mlflow.org/docs/latest/python_api/openai/index.html) and [LangChain](https://mlflow.org/docs/latest/python_api/mlflow.langchain.html) MLflow model flavors to serving. It is also applicable to other SaaS models requiring credentials with the understanding that the access pattern is based on using environment variables and API keys and tokens.

### Step 1: Create a secret scope

During model serving, the secrets are retrieved from Databricks secrets by the secret scope and key. These get assigned to the secret environment variable names that can be used inside the model.

First, create a secret scope. See [Manage secret scopes](<../../26_Security_compliance/secrets/_index.md>).

The following are CLI commands:

```bash
databricks secrets create-scope my_secret_scope
```

You can then add your secret to a desired secret scope and key as shown below:

```bash
databricks secrets put-secret my_secret_scope my_secret_key
```

The secret information and the name of the environment variable can then be passed to your endpoint configuration during endpoint creation or as an update to the configuration of an existing endpoint.

### Step 2: Add secret scopes to endpoint configuration

You can add the secret scope to an environment variable and pass that variable to your endpoint during endpoint creation or configuration updates. See [Create custom model serving endpoints](<../create_manage_serving_endpoints/_index.md>).

#### Serving UI

From the Serving UI, you can add an environment variable in **Advanced configurations**. The secrets based environment variable must be provided using the following syntax: `{{secrets/scope/key}}`. Otherwise, the environment variable is considered a plain text environment variable.

![Create a model serving endpoint](<../../_media/add_env_variable_31f089_fac0f5.png>)

#### REST API

The following is an example for creating a serving endpoint using the REST API. During model serving endpoint creation and configuration updates, you are able to provide a list of secret environment variable specifications for each served model inside the API request using `environment_vars` field.

The following example assigns the value from the secret created in the provided code to the environment variable `OPENAI_API_KEY`.

```json
{
  "name": "endpoint-name",
  "config": {
    "served_entities": [
      {
        "entity_name": "model-name",
        "entity_version": "1",
        "workload_size": "Small",
        "scale_to_zero_enabled": "true",
        "environment_vars": {
          "OPENAI_API_KEY": "{{secrets/my_secret_scope/my_secret_key}}"
        }
      }
    ]
  }
}
```

You can also update a serving endpoint, as in the following `PUT /api/2.0/serving-endpoints/{name}/config` REST API example:

```json
{
  "served_entities": [
    {
      "entity_name": "model-name",
      "entity_version": "2",
      "workload_size": "Small",
      "scale_to_zero_enabled": "true",
      "environment_vars": {
        "OPENAI_API_KEY": "{{secrets/my_secret_scope/my_secret_key}}"
      }
    }
  ]
}
```

#### WorkspaceClient SDK

The following is an example for creating a serving endpoint using the WorkspaceClient SDK. During model serving endpoint creation and configuration updates, you are able to provide a list of secret environment variable specifications for each served model inside the API request using `environment_vars` field.

The following example assigns the value from the secret created in the provided code to the environment variable `OPENAI_API_KEY`.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import ServedEntityInput, EndpointCoreConfigInput, ServingModelWorkloadType

w = WorkspaceClient()

endpoint_name = "example-add-model"
model_name = "main.default.addmodel"
w.serving_endpoints.create_and_wait(
    name=endpoint_name,
    config=EndpointCoreConfigInput(
        served_entities=[
            ServedEntityInput(
                entity_name = model_name,
                entity_version = "2",
                workload_type = ServingModelWorkloadType("CPU"),
                workload_size = "Small",
                scale_to_zero_enabled = False,
                environment_vars = {
                    "OPENAI_API_KEY": "{{secrets/my_secret_scope/my_secret_key}}"
                }
            )
        ]
    )
)
```

#### MLflow Deployments SDK

The following is an example for creating a serving endpoint using the Mlflow Deployments SDK. During model serving endpoint creation and configuration updates, you are able to provide a list of secret environment variable specifications for each served model inside the API request using `environment_vars` field.

The following example assigns the value from the secret created in the provided code to the environment variable `OPENAI_API_KEY`.

```python
from mlflow.deployments import get_deploy_client

client = get_deploy_client("databricks")
endpoint = client.create_endpoint(
    name="unity-catalog-model-endpoint",
    config={
        "served_entities": [
            {
                "name": "ads-entity"
                "entity_name": "catalog.schema.my-ads-model",
                "entity_version": "3",
                "workload_size": "Small",
                "scale_to_zero_enabled": True,
                "environment_vars": {
                    "OPENAI_API_KEY": "{{secrets/my_secret_scope/my_secret_key}}"
                }
            }
        ]
    }
)
```

After the endpoint is created or updated, model serving automatically fetches the secret key from the Databricks secrets scope and populates the environment variable for your model inference code to use.

## Notebook example

See the following notebook for an example of how to configure an OpenAI API key for a LangChain Retrieval QA Chain deployed behind the model serving endpoints with secret-based environment variables.

#### Configure access to resources from model serving endpoints notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/configure-access-resources-from-model-serving.html)
