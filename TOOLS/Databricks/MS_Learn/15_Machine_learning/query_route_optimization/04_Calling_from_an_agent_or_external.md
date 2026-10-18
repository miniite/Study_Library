---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/query_route_optimization/04_Calling_from_an_agent_or_external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query route-optimized serving endpoints - Calling from an agent or external application

[← Fetch an OAuth token and query the endpoint](<03_Fetch_an_OAuth_token_and_query_the.md>) · [Troubleshooting →](<05_Troubleshooting.md>) · section 4/5 of [Query route-optimized serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to query route-optimized model serving endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-route-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI coding assistants and external applications that query route-optimized endpoints cannot use a developer's personal access token or workspace OAuth tokens. They must use a service principal with the OAuth M2M flow and include `authorization_details` in the token request. The flow is:

1. Create a service principal at the account level and an OAuth secret for it. See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).
2. Assign the service principal to the workspace and grant it `CAN_QUERY` on the endpoint.
3. From the application, mint an endpoint-scoped token by calling `POST <workspace-host>/oidc/v1/token` with the service principal credentials and `authorization_details` referencing the endpoint ID. See [Fetch an OAuth token manually](#manual).
4. Invoke the route-optimized URL with the resulting token.

The [Quick start](#quick-start) section above contains a single copy-pasteable script that covers every step.
