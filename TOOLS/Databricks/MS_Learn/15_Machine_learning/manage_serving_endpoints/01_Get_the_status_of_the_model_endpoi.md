---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_serving_endpoints/01_Get_the_status_of_the_model_endpoi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model serving endpoints - Get the status of the model endpoint

[← overview](<_index.md>) · [Stop a model serving endpoint →](<02_Stop_a_model_serving_endpoint.md>) · section 1/6 of [Manage model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to manage model serving endpoints with Model Serving for model deployment and model inference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can check the status of an endpoint using the **Serving** UI or programmatically using the REST API, Databricks Workspace Client, or MLflow Deployments SDK.

Endpoint statuses can be `Ready`, `Ready (Update failed)`, `Not ready (Updating)`, `Not ready (Update failed)`, or `Not ready (Stopped)`. Readiness refers to whether or not an endpoint can be queried. Updated failed indicates the latest change to the endpoint was unsuccessful. Stopped means the endpoint was stopped.

Endpoint configuration update times depend on the details of the update and can take 10-25 minutes. To check the status of the update, you can ask Genie Code to provide you with status details including the time left in the update.

### UI

The **Serving endpoint state** indicator at the top of an endpoint's details page:

![Check endpoint status using the endpoint details Serving UI.](<../../_media/get_endpoint_status_d275e3_dc8eae.png>)

![Check endpoint status using the list endpoints Serving UI.](<../../_media/list_endpoints_status_3909be_aad38f.png>)

### REST API

```bash
GET /api/2.0/serving-endpoints/{name}
```

In the following example response, the `state.ready` field is "READY", which means the endpoint is ready to receive traffic. The `state.update_state` field is `NOT_UPDATING` and `pending_config` is no longer returned because the update was finished successfully.

```json
{
  "name": "unity-model-endpoint",
  "creator": "customer@example.com",
  "creation_timestamp": 1666829055000,
  "last_updated_timestamp": 1666829055000,
  "state": {
    "ready": "READY",
    "update_state": "NOT_UPDATING"
  },
  "config": {
    "served_entities": [
      {
        "name": "my-ads-model",
        "entity_name": "myCatalog.mySchema.my-ads-model",
        "entity_version": "1",
        "workload_size": "Small",
        "scale_to_zero_enabled": false,
        "state": {
          "deployment": "DEPLOYMENT_READY",
          "deployment_state_message": ""
        },
        "creator": "customer@example.com",
        "creation_timestamp": 1666829055000
      }
    ],
    "traffic_config": {
      "routes": [
        {
          "served_model_name": "my-ads-model",
          "traffic_percentage": 100
        }
      ]
    },
    "config_version": 1
  },
  "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "permission_level": "CAN_MANAGE"
}
```

### Databricks Workspace Client

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
endpoint = w.serving_endpoints.get(name="my-endpoint")
print(f"Endpoint state: {endpoint.state.ready}")
print(f"Update state: {endpoint.state.config_update}")
```

### MLflow Deployments SDK

```python
from mlflow.deployments import get_deploy_client

client = get_deploy_client("databricks")
endpoint = client.get_endpoint(endpoint="my-endpoint")
print(f"Endpoint state: {endpoint['state']}")
print(f"Endpoint config: {endpoint['config']}")
```
