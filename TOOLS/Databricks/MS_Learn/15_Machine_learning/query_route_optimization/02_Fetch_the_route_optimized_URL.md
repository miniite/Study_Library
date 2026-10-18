---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/query_route_optimization/02_Fetch_the_route_optimized_URL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query route-optimized serving endpoints - Fetch the route-optimized URL

[← Requirements + Quick start: end-to-end query recipe](<01_Requirements_Quick_start_end_to_en.md>) · [Fetch an OAuth token and query the endpoint →](<03_Fetch_an_OAuth_token_and_query_the.md>) · section 2/5 of [Query route-optimized serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to query route-optimized model serving endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Starting **September 22, 2025**, all newly created route-optimized endpoints must be queried exclusively through the route-optimized URL. Endpoints created after this date do not support querying through the workspace URL.

If your route-optimized endpoint was created **before September 22, 2025**:

- The standard workspace URL can also be used to query the endpoint. The standard workspace URL path does **not** provide the benefits of route optimization.

  `https://<databricks-workspace>/serving-endpoints/<endpoint-name>/invocations`
- Route-optimized endpoints created before this date continue to support both invocations URLs: the route-optimized URL path and the standard workspace URL path.

When you create a route-optimized endpoint, the following route-optimized URL is created for the endpoint.

`https://<unique-id>.<shard>.serving.azuredatabricks.net/<workspace-id>/serving-endpoints/<endpoint-name>/invocations`

You can get this URL from the following:

### Serving UI

![route-optimized endpoint URL](<../../_media/route_opt_endpoint_url_811bae_5e34ee.png>)

### REST API

Use the [`GET /api/2.0/serving-endpoints/{name}`](https://docs.databricks.com/api/workspace/servingendpoints/get) API call. The URL is present in the response object of the endpoint as `endpoint_url`. This field is only populated if the endpoint is route-optimized.

```bash
GET /api/2.0/serving-endpoints/my-endpoint
{
  "name": "my-endpoint"
}
```

### Databricks SDK

Use the [`Serving Endpoints API get`](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/serving/serving_endpoints.html#databricks.sdk.service.serving.ServingEndpointsExt.get) call. The URL is present in the response object of the endpoint as `endpoint_url`. This field is only populated if the endpoint is route-optimized.

```python
from databricks.sdk import WorkspaceClient

workspace = WorkspaceClient()

workspace.serving_endpoints.get("my-endpoint")
```
