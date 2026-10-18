---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_timeouts/01_Model_deployment_timeouts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug model serving timeouts - Model deployment timeouts

[← overview](<_index.md>) · [Server-side timeouts →](<02_Server_side_timeouts.md>) · section 1/5 of [Debug model serving timeouts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about the different types of model serving timeouts that might occur when using Model Serving and how to debug them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you deploy a model or update an existing deployment using Model Serving, the process might time out for a number of reasons. The **Events** tab of the model serving endpoint page records timeout messages. Search on ***"timed out"*** to find them.

Note

The deployment process times out if the container build and model deployment exceed a certain duration that is dependent on the endpoint workload configuration. Check your configuration before deploying and compare it to previous successful deployments.

The container build has no hard limit, but retries up to 3 times. The deployment after the container is built will wait up to 30 minutes for CPU workloads, 60 minutes for GPU small or medium workloads, and 120 minutes for GPU large workloads before timing out.

![Model Serving Endpoint Events Tab](<../../_media/model_serving_endpoint_events_tab_81a143_84a952.png>)

If you find a **"timed out"** message, navigate to the **Logs** tab and examine the build logs to determine the cause. Examples include library dependency issues, resource constraints, configuration issues and so on.

![Model Serving Endpoint Build Logs](<../../_media/model_serving_endpoint_build_logs_f188ac_34faba.png>)

See [Debug after container build failure](<../model_serving_debug/_index.md>).
