---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/rate_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/rate-limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply rate limits to model and MCP services

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/rate-limits)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure rate limits for AI services using Unity Gateway to manage capacity and costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/rate-limits](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/rate-limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure rate limits for [Unity Gateway](<../28_AI_governance/ai_gateway.md>) AI services. Rate limits let you enforce consumption limits on a model service or MCP service to manage capacity and costs.

Rate limits are part of a service's configuration. You can set them in the UI or programmatically when you [create or update a model service](<model_services/_index.md>) or [MCP service](<register_mcp_service.md>) with the REST API, the Azure Databricks SDKs, the Azure Databricks CLI, or Terraform.

## Requirements

- A Azure Databricks workspace in an [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).

## Configure rate limits on a model service or MCP service

You can set rate limits based on requests per minute (QPM) or tokens per minute (TPM), depending on the service type:

- **Model services**: Set requests-per-minute (QPM) and tokens-per-minute (TPM) limits.
- **MCP services**: Set requests-per-minute (QPM) limits. Token-based limits don't apply to MCP services.

To enable rate limits, select **Rate limits** when configuring your model service or MCP service. You can define rate limits at the following levels:

| Field | Description |
| --- | --- |
| **Service** | Specify the maximum QPM or TPM that the entire service can handle. This limit applies to all traffic, regardless of the user. |
| **User (Default)** | Specify a default per-user rate limit that applies to all users of the service, unless a more specific, custom rate limit is defined. |
| **Custom rate limits** | Custom rate limits can be specified for:   - **Individual users or service principals**: These take priority over user group custom rate limits. - **User groups**: This limit is a shared rate limit for all members of the group. |

## Details and behavior

- Rate limits apply only to users with permission to query the service.
- By default, there are no rate limits configured for users or the service.
- The service rate limit is a global maximum. If this limit is exceeded, all requests to the service are blocked, regardless of any user-specific or group-specific rate limits.
- If a service, user, or service principal has both a request-based rate limit and token-based rate limit specified, the more restrictive rate limit is enforced.
- Custom rate limits override the **User (Default)** rate limit.
  - If a user belongs to both a user-specific limit and a group-specific limit, the user-specific limit is enforced.
  - If a user belongs to multiple user groups with different QPM or TPM rate limits, the user is rate limited if they exceed all of the QPM rate limits or all of the TPM rate limits of their user groups.

### Rate limiter behavior

When a rate limit is exceeded, the service returns an HTTP 429 (Too Many Requests) response. Clients should implement retry logic with exponential backoff.

The rate limiter is designed for low latency, which means the following behaviors are expected:

- Concurrent requests are not checked ahead of time. The system records usage after a response is sent, so if several requests arrive at the same moment, they can all go through before usage is counted. Later requests are then rejected until capacity recovers. In practice, you may see bursts of traffic followed by brief pauses in a repeating pattern.
- Limits are enforced independently across service instances, so short bursts slightly above the configured limit can occur, especially right after a service is created or updated.

Over a longer time window, the average request rate converges to the configured limit.

## Limitations

- You can specify a maximum of 20 rate limits per service.
- You can specify a maximum of 5 group-specific rate limits per service.

## Additional resources

- [Configure routing and fallbacks for models](<configure_traffic_splitting.md>)
- [Track model usage](<usage_tracking/_index.md>)
- [Log requests and responses to inference tables](<inference_tables.md>)
