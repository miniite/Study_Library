---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/store_env_variable_model_serving/02_Log_feature_lookup_DataFrames_to_i"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/store-env-variable-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure access to resources from model serving endpoints - Log feature lookup DataFrames to inference tables

[← Requirements + Add plain text environment variables](<01_Requirements_Add_plain_text_enviro.md>) · [Add secrets-based environment variables →](<03_Add_secrets_based_environment_vari.md>) · section 2/3 of [Configure access to resources from model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to configure access to external and private resources from model serving endpoints with secret-based environment variables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/store-env-variable-model-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/store-env-variable-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you have inference tables enabled on your endpoint, you can log your [automatic feature lookup data frame](<../automatic_feature_lookup.md>) to that inference table using `ENABLE_FEATURE_TRACING`. This requires MLflow 2.14.0 or above.

Set `ENABLE_FEATURE_TRACING` as an environment variable in the Serving UI, REST API or SDK when you create or update an endpoint.

### Serving UI

1. In **Advanced configurations**, select \*\* + Add environment variables\*\*.
2. Type `ENABLE_FEATURE_TRACING` as the environment name.
3. In the field to the right type `true`.

![Create a model serving endpoint](<../../_media/add_env_variable_31f089_fac0f5.png>)

### REST API

The following is an example for creating a serving endpoint using the `POST /api/2.0/serving-endpoints` REST API and the `environment_vars` field to configure the `ENABLE_FEATURE_TRACING` environment variable.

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
          "ENABLE_FEATURE_TRACING": "true"
        }
      }
    ]
  }
}
```

### WorkspaceClient SDK

The following is an example for creating a serving endpoint using the WorkspaceClient SDK and the `environment_vars` field to configure the `ENABLE_FEATURE_TRACING` environment variable.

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
                    "ENABLE_FEATURE_TRACING": "true"
                }
            )
        ]
    )
)
```

### MLflow Deployments SDK

The following is an example for creating a serving endpoint using the Mlflow Deployments SDK and the `environment_vars` field to configure the `ENABLE_FEATURE_TRACING` environment variable.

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
                    "ENABLE_FEATURE_TRACING": "true"
                }
            }
        ]
    }
)
```
