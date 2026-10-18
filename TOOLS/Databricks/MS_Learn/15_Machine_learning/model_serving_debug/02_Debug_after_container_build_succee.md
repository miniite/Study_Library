---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_debug/02_Debug_after_container_build_succee"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debugging guide for Model Serving - Debug after container build succeeds

[← Debug your container build](<01_Debug_your_container_build.md>) · [Debug after container build failure →](<03_Debug_after_container_build_failur.md>) · section 2/3 of [Debugging guide for Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to debug and resolve common issues for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-debug); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Even if the container builds successfully, there might be issues when you run the model or during the operation of the endpoint itself. The following subsections detail common issues and how to troubleshoot them.

Note

If your model code returns `MlflowException` errors, expect the response code to be mapped to a `4xx` response. Databricks considers these model code errors to be customer-caused errors, since they can be resolved based on the resulting error message. `5xx` error codes are reserved to communicate errors where Databricks is at fault.

### Missing dependency

You might get an error like `An error occurred while loading the model. No module named <module-name>.`, which might indicate that a dependency is missing from the container. Verify that you properly denoted all the dependencies that should be included in the build of the container. Pay special attention to custom libraries and ensure that the `.whl` files are included as artifacts.

### Model fails or times out when requests are sent to the endpoint

You might receive an error like `Encountered an unexpected error while evaluating the model. Verify that the input is compatible with the model for inference.` when `predict()` is called on your model.

This error can indicate a code issue in the `predict()` function. Databricks recommends that you load the model from MLflow in a notebook and call it. Doing so highlights the issues in the `predict()` function, and you can see where the failure is happening within the method.

### Root cause analysis of failed requests

If a request to an endpoint fails, you can perform root cause analysis by using inference tables. If enabled, inference tables automatically log all requests and responses to your endpoint in a Unity Catalog table for you to query.

- See [Log requests and responses for serving endpoints (legacy)](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).

To query inference tables:

1. In your workspace, go to the **Serving** tab and select your endpoint name.
2. In the **Inference tables** section, find the inference table's fully-qualified name. For example, `my-catalog.my-schema.my-table`.
3. Run the following in a Databricks notebook:

   ```python
   %sql
   SELECT * FROM my-catalog.my-schema.my-table
   ```
4. View and filter on columns such as `request`, `response`, `request_time` and `status_code` to understand the requests and narrow down results.

   ```python
   %sql
   SELECT * FROM my-catalog.my-schema.my-table
   WHERE status_code != 200
   ```
5. If you enabled agent tracing for agents, see the **Response** column to view detailed traces. See [Enable inference tables for agents](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).

### Workspace exceeds provisioned concurrency

You might receive a `Workspace exceeded provisioned concurrency quota` error. This indicates that you have reached your workspace quota for provisioned concurrency. See [Model Serving limits and regions](<../model_serving_limits.md>) for more information about concurrency limits.

You can free up this quota by [deleting](<../manage_serving_endpoints/_index.md>) or [stopping](<../manage_serving_endpoints/_index.md>) unused endpoints.

This limit can be increased depending on region availability. Reach out to your Databricks account team and provide your workspace ID to request a concurrency increase.

### Workspace exceeds parallel requests limit

You might receive the following 429 error: `Exceeded max number of parallel requests. Please contact your Databricks representative to increase the limit`.
This limit indicates that you have reached the workspace limit on the maximum number of requests that can be sent in parallel. See [Model Serving limits and regions](<../model_serving_limits.md>) for more information about this limit.

Databricks recommends moving to [route optimized endpoints](<../route_optimization.md>), where this limit has been removed. If you cannot move to route optimized endpoints, you can either reduce the number of clients sending inference requests or contact your Databricks representative for a quota increase.

### Too many concurrent requests

You might receive the following 429 error: `Too many concurrent requests. Consider increasing the provisioned concurrency of the served entity.`
This error indicates that your endpoint's current provisioned concurrency cannot handle the incoming traffic volume. If you have enabled autoscaling for your endpoint, the system will automatically provision additional concurrency up to the endpoint's configured limit to handle the increased load. If autoscaling is not enabled, consider manually increasing the provisioned concurrency or enabling autoscaling to handle traffic spikes.
