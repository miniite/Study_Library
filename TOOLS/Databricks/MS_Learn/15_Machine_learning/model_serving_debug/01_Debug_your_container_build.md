---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_debug/01_Debug_your_container_build"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debugging guide for Model Serving - Debug your container build

[← overview](<_index.md>) · [Debug after container build succeeds →](<02_Debug_after_container_build_succee.md>) · section 1/3 of [Debugging guide for Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to debug and resolve common issues for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends reviewing logs for debugging and troubleshooting errors in your model serving workloads. See [Monitor model quality and endpoint health](<../monitor_diagnose_endpoints.md>) for information about logs and how to view them.

The event logs (click the **Events** tab) in the workspace UI contain information about the progress of a container build. A successful container build is highlighted by a `SERVED_ENTITY_CONTAINER_EVENT` event type along with a message `Container image creation finished successfully`. If you do not see any build event or message after an hour of creating the endpoint, reach out to Databricks support for assistance.

If your build is successful, but you encounter other errors see [Debug after container build succeeds](#build-success). If your build fails, see [Debug after container build failure](#build-fail).
