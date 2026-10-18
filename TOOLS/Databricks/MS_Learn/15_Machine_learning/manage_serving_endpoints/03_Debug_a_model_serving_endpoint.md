---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_serving_endpoints/03_Debug_a_model_serving_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model serving endpoints - Debug a model serving endpoint

[← Stop a model serving endpoint](<02_Stop_a_model_serving_endpoint.md>) · [Manage permissions on a model serving endpoint →](<04_Manage_permissions_on_a_model_serv.md>) · section 3/6 of [Manage model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to manage model serving endpoints with Model Serving for model deployment and model inference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Two types of logs are available to help debug issues with endpoints:

- **Model server container build logs**: Generated during endpoint initialization when the container is being created. These logs capture the setup phase including downloading the model, installing dependencies, and configuring the runtime environment. Use these logs to debug why an endpoint failed to start or is stuck during deployment.
- **Model server logs**: Generated during runtime when the endpoint is actively serving predictions. These logs capture incoming requests, model inference execution, runtime errors, and application-level logging from your model code. Use these logs to debug issues with predictions or investigate query failures.

Both log types are also accessible from the **Endpoints** UI in the **Logs** tab.

### Get container build logs

For the **build logs** for a served model you can use the following request. See [Debugging guide for Model Serving](<../model_serving_debug/_index.md>) for more information.

```bash
GET /api/2.0/serving-endpoints/{name}/served-models/{served-model-name}/build-logs
{
  "config_version": 1  // optional
}
```

### Get model server logs

For the **model server** logs for a serve model, you can use the following request:

```bash
GET /api/2.0/serving-endpoints/{name}/served-models/{served-model-name}/logs

{
  "config_version": 1  // optional
}
```
