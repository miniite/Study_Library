---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/configure_traffic_splitting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-traffic-splitting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure routing and fallbacks for models

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-traffic-splitting)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure traffic splitting, session affinity, and fallbacks for Unity Gateway model services to distribute requests across multiple model backends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-traffic-splitting](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-traffic-splitting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure traffic splitting and fallbacks for models through [Unity Gateway](<../28_AI_governance/ai_gateway.md>) model services. Traffic splitting distributes requests across multiple model backends behind a single model service. Use it to gradually roll out new models, run A/B tests, and spread load across providers.

Fallbacks add resiliency to agents and model services through redundant failovers, increasing overall availability and model independence.

Session affinity keeps requests from the same session on the same destination.

Traffic splitting and fallbacks are part of a model service's configuration. You can set them in the UI or programmatically when you [create or update a model service](<model_services/_index.md>) with the REST API, the Azure Databricks SDKs, the Azure Databricks CLI, or Terraform.

## Requirements

- A Azure Databricks workspace in an [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

## Configure traffic splitting in the UI

1. In your Azure Databricks workspace, click **AI Gateway** in the sidebar and select the model service you want to edit.
2. In the **Routing** section, click **Add another model** to add a destination entry for each model backend you want to include in the split.
3. For each destination, set **Traffic percentage** to the share of traffic you want that model to receive.
   - Percentages must sum to 100%.
4. The system saves changes automatically when all allocations sum to 100%.

Unity Gateway randomly routes each request across the configured destinations according to the traffic percentages you specify. Over time, the observed share of traffic for each destination converges to the configured percentages.

## Session affinity

When traffic splitting is configured, Azure Databricks automatically enables session affinity, which routes requests from the same session to the same destination. Whether a given request is pinned depends on the client: requests that include a session-identifying header are routed by session, while requests without one follow the weighted traffic split.

Rather than applying the weighted traffic split to every request, Unity Gateway pins each session to a single destination, taking advantage of prefix caching and producing predictable results. Headers standard to most LLM clients and coding agents identify each session. A client groups its requests into a session by sending the same header value on each, and those requests route to the same destination.

## Fallbacks

Fallbacks increase availability by retrying a failed request against backup destinations, in a priority order you define. A model service can use fallbacks with or without traffic splitting.

You can use traffic splitting and fallbacks together, but they apply at different stages of request handling:

- Traffic splitting determines the initial (primary) destination for a request.
- Fallbacks define how the system retries the request if the primary attempt fails.

When you configure both traffic splitting and fallbacks:

1. For each incoming request, traffic splitting selects one destination from the configured set, based on weights. This selection becomes the primary destination for that request.
2. The system sends the request to the primary destination.
3. If the request fails (for example, due to a 429 or 5xx error), the system retries the request against the configured fallback destinations. It tries them in the exact order specified.
4. The system attempts fallbacks sequentially until one succeeds or it exhausts all fallback options.

Note

Fallbacks are independent of traffic splitting. After the system selects a primary destination, it does not re-apply traffic splitting during retries.

![Traffic splitting and fallbacks flow on a model service](<../_media/traffic_splitting_ecf245_066108.png>)

## Observability

Routing decisions for traffic splits and fallbacks are logged to the `routing_information` field in the `system.ai_gateway.usage` system table. Query this table to verify that requests are being routed according to your configured percentages and fallback order.

```sql
SELECT
  destination_name AS destination,
  COUNT(*) AS request_count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 1) AS actual_pct
FROM system.ai_gateway.usage
WHERE
  endpoint_name = 'your-endpoint-name'
  AND event_time >= CURRENT_TIMESTAMP - INTERVAL 7 DAY
GROUP BY destination_name
ORDER BY actual_pct DESC;
```

## Limitations

- You can configure traffic splitting across a maximum of 5 destinations.
- You cannot configure traffic splitting on fallback destinations.

## Additional resources

- [Apply rate limits to model and MCP services](<rate_limits.md>)
- [Track model usage](<usage_tracking/_index.md>)
- [Log requests and responses to inference tables](<inference_tables.md>)
