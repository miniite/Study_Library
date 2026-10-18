---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_timeouts/02_Server_side_timeouts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug model serving timeouts - Server-side timeouts

[← Model deployment timeouts](<01_Model_deployment_timeouts.md>) · [Client-side timeouts: MLflow configuration →](<03_Client_side_timeouts_MLflow_config.md>) · section 2/5 of [Debug model serving timeouts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about the different types of model serving timeouts that might occur when using Model Serving and how to debug them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your endpoint is healthy according to the **Events** and **Logs** tabs of your serving endpoint, but you experience timeouts when you make calls to the endpoint, the timeout might be on the server-side. The default timeout varies depending on the type of model serving endpoint. The following table shows the default server-side timeouts for requests sent to model serving endpoints.

| Endpoint type | Request timeout limit (seconds) | Notes |
| --- | --- | --- |
| CPU or GPU serving endpoints | Default 597 | This limit cannot be increased. |
| Foundation model serving endpoints | Default 597 | This limit cannot be increased. |
| Open model serving endpoints (streaming requests) | Default 1,800 | Applies only to streaming requests to open models, except the legacy Meta Llama 3.1 8B, 70B, and 405B models, which use 597 seconds. Non-streaming requests use the 597-second limit. |

To determine if you experienced a server-side timeout, see if your requests are timing out before or after the limits listed above.

- If your request consistently fails at the limit, then it's likely a server-side timeout.
- If your request fails earlier than the limit, it might be due to configuration issues.
  - Check the service logs to determine if there are any other errors.
  - Confirm that the model has worked locally, like from a notebook, or on previous requests on earlier versions.
