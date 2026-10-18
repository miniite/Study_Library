---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/create_manage_serving_endpoints/02_Create_an_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create custom model serving endpoints - Create an endpoint

[← Requirements + Identity and access](<01_Requirements_Identity_and_access.md>) · [Modify a custom model endpoint →](<03_Modify_a_custom_model_endpoint.md>) · section 2/4 of [Create custom model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to create and configure model serving endpoints that serve custom models or custom code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Serving UI

You can create an endpoint for model serving with the **Serving** UI.

1. Click **Serving** in the sidebar to display the Serving UI.
2. Click **Create serving endpoint**.

   ![Model serving pane in Databricks UI](<../../_media/serving_pane_22b8a7_e1d196.png>)

For models in Unity Catalog (recommended) or the legacy [Workspace Model Registry](<../workspace_model_registry/_index.md>):

1. In the **Name** field provide a name for your endpoint.

   - Endpoint names cannot use the `databricks-` prefix. This prefix is reserved for Databricks preconfigured endpoints.
2. In the **Served entities** section

   1. Click into the **Entity** field to open the **Select served entity** form.
   2. Select either **My models- Unity Catalog** or **My models- Model Registry** based on where your model is registered. The form dynamically updates based on your selection.
      - Not all models are custom models. Models can be [foundation models](<../../12_Unity_Gateway/create_foundation_model_endpoints/_index.md>) or features for [feature serving](<../feature_function_serving/_index.md>).
   3. Select which model and model version you want to serve.
   4. Select the percentage of traffic to route to your served model.
   5. Select what size compute to use. You can use CPU or GPU computes for your workloads. See [Compute type](<../custom_models/03_Compute_type.md#compute-type>) for available workload types, including the `CPU_MEDIUM` and `CPU_LARGE` options for models that need more memory than the standard `CPU` type. For GPU code examples, see [GPU workload types](#gpu).
   6. Under **Compute Scale-out**, select the size of the compute scale out that corresponds with the number of requests this served model can process at the same time. This number should be roughly equal to QPS x model run time. For customer-defined compute settings, see [model serving limits](<../model_serving_limits.md>).
      1. Available sizes are **Small** for 0-4 requests, **Medium** 8-16 requests, and **Large** for 16-64 requests.
   7. Specify if the endpoint should scale to zero when not in use. Scale to zero is not recommended for production endpoints, as capacity is not guaranteed when scaled to zero. When an endpoint scales to zero, there is additional latency, also referred to as a cold start, when the endpoint scales back up to serve requests.
   8. Under **Advanced configuration**, you can:
      - Rename the served entity to customize how it appears in the endpoint.
      - Add environment variables to [connect to resources](<../store_env_variable_model_serving/_index.md>) from your endpoint or [log your feature lookup DataFrame](<../store_env_variable_model_serving/_index.md>) to the endpoint's inference table. Logging the feature lookup DataFrame requires MLflow 2.14.0 or above.
   9. (Optional) To add additional served entities to your endpoint, click **Add served entity** and repeat the configuration steps above. You can serve multiple models or model versions from a single endpoint and control the traffic split between them. See [serve multiple models](<../serve_multiple_models_to_serving_endpoint.md>) for more information.
3. In the **Route optimization** section, you can enable route optimization for your endpoint. Route optimization is recommended for endpoints with high QPS and throughput requirements. See [Route optimization on serving endpoints](<../route_optimization.md>).
4. In the **AI Gateway** section, you can select which governance features to enable on your endpoint. See [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>).
5. Click **Create**. The **Serving endpoints** page appears with **Serving endpoint state** shown as Not Ready.

   ![Create a model serving endpoint](<../../_media/create_endpoint_bc3906_36571e.png>)

### REST API

You can create endpoints using the REST API. See [POST /api/2.0/serving-endpoints](https://docs.databricks.com/api/workspace/servingendpoints/create) for endpoint configuration parameters.

The following example creates an endpoint that serves the third version of the `my-ads-model` model that is registered in the Unity Catalog model registry. To specify a model from Unity Catalog, provide the full model name including parent catalog and schema such as, `catalog.schema.example-model`. This example uses custom-defined concurrency with `min_provisioned_concurrency` and `max_provisioned_concurrency`. Concurrency values must be multiples of 4.

```bash
POST /api/2.0/serving-endpoints

{
  "name": "uc-model-endpoint",
  "config":
  {
    "served_entities": [
      {
        "name": "ads-entity",
        "entity_name": "catalog.schema.my-ads-model",
        "entity_version": "3",
        "min_provisioned_concurrency": 4,
        "max_provisioned_concurrency": 12,
        "scale_to_zero_enabled": false
      }
    ]
  }
}
```

The following is an example response. The endpoint's `config_update` state is `NOT_UPDATING` and the served model is in a `READY` state.

```json
{
  "name": "uc-model-endpoint",
  "creator": "user@email.com",
  "creation_timestamp": 1700089637000,
  "last_updated_timestamp": 1700089760000,
  "state": {
    "ready": "READY",
    "config_update": "NOT_UPDATING"
  },
  "config": {
    "served_entities": [
      {
        "name": "ads-entity",
        "entity_name": "catalog.schema.my-ads-model",
        "entity_version": "3",
        "min_provisioned_concurrency": 4,
        "max_provisioned_concurrency": 12,
        "scale_to_zero_enabled": false,
        "workload_type": "CPU",
        "state": {
          "deployment": "DEPLOYMENT_READY",
          "deployment_state_message": ""
        },
        "creator": "user@email.com",
        "creation_timestamp": 1700089760000
      }
    ],
    "config_version": 1
  },
  "tags": [
    {
      "key": "team",
      "value": "data science"
    }
  ],
  "id": "e3bd3e471d6045d6b75f384279e4b6ab",
  "permission_level": "CAN_MANAGE",
  "route_optimized": false
}
```

### MLflow Deployments SDK

[MLflow Deployments](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html?highlight=deployments#mlflow.deployments.DatabricksDeploymentClient) provides an API for create, update and deletion tasks. The APIs for these tasks accept the same parameters as the REST API for serving endpoints. See [POST /api/2.0/serving-endpoints](https://docs.databricks.com/api/workspace/servingendpoints/create) for endpoint configuration parameters.

The following example creates an endpoint that serves the third version of the `my-ads-model` model that is registered in the Unity Catalog model registry. You must provide the full model name including parent catalog and schema such as, `catalog.schema.example-model`. This example uses custom-defined concurrency with `min_provisioned_concurrency` and `max_provisioned_concurrency`. Concurrency values must be multiples of 4.

```python
import mlflow
from mlflow.deployments import get_deploy_client

mlflow.set_registry_uri("databricks-uc")
client = get_deploy_client("databricks")

endpoint = client.create_endpoint(
    name="unity-catalog-model-endpoint",
    config={
        "served_entities": [
            {
                "name": "ads-entity",
                "entity_name": "catalog.schema.my-ads-model",
                "entity_version": "3",
                "min_provisioned_concurrency": 4,
                "max_provisioned_concurrency": 12,
                "scale_to_zero_enabled": False
            }
        ]
    }
)
```

### Workspace Client

The following example shows how to create an endpoint using the Databricks Workspace Client SDK.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import EndpointCoreConfigInput, ServedEntityInput

w = WorkspaceClient()

w.serving_endpoints.create(
    name="uc-model-endpoint",
    config=EndpointCoreConfigInput(
        served_entities=[
            ServedEntityInput(
                name="ads-entity",
                entity_name="catalog.schema.my-ads-model",
                entity_version="3",
                workload_size="Small",
                scale_to_zero_enabled=False
            )
        ]
    )
)
```

You can also:

- [Enable inference tables](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>) to automatically capture incoming requests and outgoing responses to your model serving endpoints.
- If you have inference tables enabled on your endpoint, you can [log your feature lookup DataFrame](<../store_env_variable_model_serving/_index.md>) to the inference table.

You can also add environment variables to store credentials for model serving. See [Configure access to resources from model serving endpoints](<../store_env_variable_model_serving/_index.md>)

### GPU workload types

GPU deployment is compatible with the following package versions:

- PyTorch 1.13.0 - 2.0.1
- TensorFlow 2.5.0 - 2.13.0
- MLflow 2.4.0 and above

The following examples show how to create GPU endpoints using different methods.

#### Serving UI

To configure your endpoint for GPU workloads with the **Serving** UI, select the desired GPU type from the **Compute Type** dropdown when creating your endpoint. Follow the same steps in [Create an endpoint](#create), but select a GPU workload type instead of CPU.

#### REST API

To deploy your models using GPUs, include the `workload_type` field in your endpoint configuration.

```text
POST /api/2.0/serving-endpoints

{
  "name": "gpu-model-endpoint",
  "config": {
    "served_entities": [{
      "entity_name": "catalog.schema.my-gpu-model",
      "entity_version": "1",
      "workload_type": "GPU_SMALL",
      "workload_size": "Small",
      "scale_to_zero_enabled": false
    }]
  }
}
```

#### MLflow Deployments SDK

The following example shows how to create a GPU endpoint using the MLflow Deployments SDK.

```python
import mlflow
from mlflow.deployments import get_deploy_client

mlflow.set_registry_uri("databricks-uc")
client = get_deploy_client("databricks")

endpoint = client.create_endpoint(
    name="gpu-model-endpoint",
    config={
        "served_entities": [{
            "entity_name": "catalog.schema.my-gpu-model",
            "entity_version": "1",
            "workload_type": "GPU_SMALL",
            "workload_size": "Small",
            "scale_to_zero_enabled": False
        }]
    }
)
```

#### Workspace Client

The following example shows how to create a GPU endpoint using the Databricks Workspace Client SDK.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import EndpointCoreConfigInput, ServedEntityInput

w = WorkspaceClient()

w.serving_endpoints.create(
    name="gpu-model-endpoint",
    config=EndpointCoreConfigInput(
        served_entities=[
            ServedEntityInput(
                entity_name="catalog.schema.my-gpu-model",
                entity_version="1",
                workload_type="GPU_SMALL",
                workload_size="Small",
                scale_to_zero_enabled=False
            )
        ]
    )
)
```

The available GPU workload types depend on your cloud provider, as summarized in the following table.

| GPU workload type | GPU instance | GPU memory |
| --- | --- | --- |
| `GPU_SMALL` | 1xT4 | 16GB |
| `GPU_LARGE` | 1xA100 | 80GB |
| `GPU_LARGE_2` | 2xA100 | 160GB |
| `GPU_LARGE_4` | 4xA100 | 320GB |

For GPU endpoints, the concurrency value determines the number of replicas allocated to serve your model. The number of replicas equals the concurrency value divided by 4. For example, setting `min_provisioned_concurrency` to 12 provisions 3 replicas.
