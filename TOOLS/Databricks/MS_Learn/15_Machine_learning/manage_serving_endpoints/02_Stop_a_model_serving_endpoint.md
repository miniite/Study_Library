---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_serving_endpoints/02_Stop_a_model_serving_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model serving endpoints - Stop a model serving endpoint

[← Get the status of the model endpoint](<01_Get_the_status_of_the_model_endpoi.md>) · [Debug a model serving endpoint →](<03_Debug_a_model_serving_endpoint.md>) · section 2/6 of [Manage model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to manage model serving endpoints with Model Serving for model deployment and model inference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can temporarily stop a model serving endpoint and start it later. When an endpoint is stopped:

- The resources provisioned for it are shut down.
- The endpoint is not able to serve queries until it is started again.
- Only endpoints that serve [custom models](<../custom_models/_index.md>) and have no in-progress updates can be stopped.
- Stopped endpoints do not count against the resource quota.
- Queries sent to a stopped endpoint return a 400 error.

### Stop an endpoint

#### UI

Click **Stop** in the upper-right corner.

![Stop a model serving endpoint using the Serving UI.](<../../_media/stop_endpoint_69bdb2_127f33.png>)

#### REST API

```bash
POST /api/2.0/serving-endpoints/{name}/config:stop
```

### Start an endpoint

Starting an endpoint creates a new config version with the same properties as the existing stopped config.

When you are ready to start a stopped model serving endpoint:

#### UI

Click **Start** in the upper-right corner.

![Start a model serving endpoint using the Serving UI.](<../../_media/start_endpoint_e74706_42ce6a.png>)

#### REST API

```bash
POST /api/2.0/serving-endpoints/{name}/config:start
```

## Delete a model serving endpoint

Deleting an endpoint disables usage and deletes all data associated with the endpoint. You cannot undo deletion.

### UI

Click the kebab menu at the top and select **Delete**.

![Delete a model serving endpoint using the Serving UI.](<../../_media/delete_endpoint_33ab40_8f3791.png>)

### REST API

```bash
DELETE /api/2.0/serving-endpoints/{name}
```

### MLflow Deployments SDK

```python
from mlflow.deployments import get_deploy_client

client = get_deploy_client("databricks")
client.delete_endpoint(endpoint="chat")
```
