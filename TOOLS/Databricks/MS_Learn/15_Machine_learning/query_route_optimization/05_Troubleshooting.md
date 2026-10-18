---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/query_route_optimization/05_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query route-optimized serving endpoints - Troubleshooting

[← Calling from an agent or external application](<04_Calling_from_an_agent_or_external.md>) · [overview ↑](<_index.md>) · section 5/5 of [Query route-optimized serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to query route-optimized model serving endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Error | Cause | Fix |
| --- | --- | --- |
| `401 Malformed token` returned from the route-optimized URL | The token is a personal access token or a cluster runtime token rather than an OAuth JWT. Route-optimized endpoints only accept OAuth tokens. | Use a service principal with the OAuth M2M flow to fetch an OAuth token. See [Fetch an OAuth token programmatically](#oauth-details). |
| `401 Missing authorization details for accessing model serving endpoints` returned from the route-optimized URL | The token request omitted the `authorization_details` claim that downscopes the token to the specific endpoint. A plain `scope=all-apis` token is not sufficient. | Pass `authorization_details` referencing the endpoint ID and the `query_inference_endpoint` action when calling `/oidc/v1/token`. See [Fetch an OAuth token manually](#manual). |
| `400 This is a route-optimized endpoint. Please use the correct route-optimized URL provided: ...` | You sent the request to the workspace URL `https://<workspace>/serving-endpoints/<name>/invocations` instead of the route-optimized URL. | Use the URL returned in the `endpoint_url` field of `GET /api/2.0/serving-endpoints/<name>`. See  [Fetch the route-optimized URL](#fetch-url). |
| `403 Permission denied` returned from the route-optimized URL even though the OAuth token has `authorization_details` | The service principal does not have `CAN_QUERY` on the endpoint, or the action in `authorization_details` does not match the granted permission. | Grant `CAN_QUERY` on the endpoint to the service principal and use `query_inference_endpoint` as the action. See [Manage permissions on a model serving endpoint](<../manage_serving_endpoints/_index.md>). |
| `invalid_scope` returned from `/oidc/v1/token` | The token request passed a scope value other than `all-apis`. | The only supported scope for route-optimized endpoint tokens is `all-apis`. Endpoint downscoping happens through `authorization_details`, not `scope`. |
