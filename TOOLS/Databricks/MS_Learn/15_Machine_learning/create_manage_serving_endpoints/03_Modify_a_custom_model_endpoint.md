---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/create_manage_serving_endpoints/03_Modify_a_custom_model_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create custom model serving endpoints - Modify a custom model endpoint

[← Create an endpoint](<02_Create_an_endpoint.md>) · [Notebook examples →](<04_Notebook_examples.md>) · section 3/4 of [Create custom model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create and configure model serving endpoints that serve custom models or custom code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After enabling a custom model endpoint, you can update the compute configuration as desired. This configuration is particularly helpful if you need additional resources for your model. Workload size and compute configuration play a key role in what resources are allocated for serving your model.

Note

Configuration and served-entity updates re-validate the endpoint's recorded creator workspace membership and per-served-entity grants. Confirm both still hold before submitting an update; see [Identity and access](#permissions).

To avoid update failures:

- Use a long-lived service principal owned by your team as the endpoint creator.
- Do not use a personal user account that might be deactivated or removed from the workspace later.
- The recorded creator must remain a workspace member for the lifetime of the endpoint.

Note

Updates to the endpoint configuration can fail. When failures occur the existing active configuration stays effective as if the update didn’t happen.

Verify that the update was successfully applied by reviewing the [status of your endpoint](<../manage_serving_endpoints/_index.md>).

Until the new configuration is ready, the old configuration keeps serving prediction traffic. While there is an update in progress, another update cannot be made. However, you can cancel an in progress update from the Serving UI.

### Serving UI

After you enable a model endpoint, select **Edit endpoint** to modify the compute configuration of your endpoint.

![Edit endpoint button](<../../_media/edit_endpoint_88a6b1_4c2ba9.png>)

You can change most aspects of the endpoint configuration, except for the endpoint name and certain immutable properties.

You can cancel an in progress configuration update by selecting **Cancel update** on the endpoint's details page.

### REST API

The following is an endpoint configuration update example using the REST API. See [PUT /api/2.0/serving-endpoints/{name}/config](https://docs.databricks.com/api/workspace/servingendpoints/updateconfig).

```bash
PUT /api/2.0/serving-endpoints/{name}/config

{
  "name": "unity-catalog-model-endpoint",
  "config":
  {
    "served_entities": [
      {
        "entity_name": "catalog.schema.my-ads-model",
        "entity_version": "5",
        "workload_size": "Small",
        "scale_to_zero_enabled": true
      }
    ],
    "traffic_config":
    {
      "routes": [
        {
          "served_model_name": "my-ads-model-5",
          "traffic_percentage": 100
        }
      ]
    }
  }
}
```

### MLflow Deployments SDK

The MLflow Deployments SDK uses the same parameters as the REST API, see [PUT /api/2.0/serving-endpoints/{name}/config](https://docs.databricks.com/api/workspace/servingendpoints/updateconfig) for request and response schema details.

The following code sample uses a model from the Unity Catalog model registry:

```python
import mlflow
from mlflow.deployments import get_deploy_client

mlflow.set_registry_uri("databricks-uc")
client = get_deploy_client("databricks")

endpoint = client.update_endpoint_config(
  endpoint=f"{endpointname}",
  config={
    "served_entities": [
        {
            "entity_name": f"{catalog}.{schema}.{model_name}",
            "entity_version": "1",
            "workload_size": "Small",
            "scale_to_zero_enabled": True
        }
    ],
    "traffic_config": {
        "routes": [
            {
                "served_model_name": f"{model_name}-1",
                "traffic_percentage": 100
            }
        ]
    }
  }
)
```

## Scoring a model endpoint

To score your model, send requests to the model serving endpoint.

- See [Query serving endpoints for custom models](<../score_custom_model_endpoints/_index.md>).
- See [Use foundation models](<../../12_Unity_Gateway/score_foundation_models/_index.md>).

## Additional resources

- [Manage model serving endpoints](<../manage_serving_endpoints/_index.md>).
- [External models](<../../12_Unity_Gateway/external_models/_index.md>).
- If you prefer to use Python, you can use the [Databricks real-time serving Python SDK](https://databricks-sdk-py.readthedocs.io/en/latest/dbdataclasses/serving.html).
