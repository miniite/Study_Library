---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/configure_ai_gateway_endpoints/02_Configure_AI_Gateway_legacy_using"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure governance on model serving endpoints (legacy) - Configure AI Gateway (legacy) using the UI

[← Requirements](<01_Requirements.md>) · [Usage tracking table schemas →](<03_Usage_tracking_table_schemas.md>) · section 2/3 of [Configure governance on model serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Configure usage tracking, payload logging, rate limits, and guardrails on a model serving endpoint (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the **AI Gateway** section of the endpoint creation page, you can individually configure AI Gateway (legacy) features. See [Supported features](<../overview_serving_endpoints.md#supported>) for which features are available on external model serving endpoints and provisioned throughput endpoints.

![Configure AI Gateway (legacy) features](<../../_media/ai_gateway_ui_d2a422_6070f7.png>)

The following table summarizes how to configure AI Gateway (legacy) during endpoint creation using the Serving UI. If you prefer to do this programmatically, see the [Notebook example](#notebook).

| Feature | How to enable | Details |
| --- | --- | --- |
| Usage tracking | Select **Enable usage tracking** to enable tracking and monitoring of data usage metrics. | - - You must have Unity Catalog enabled.   - The following system tables will be automatically shared:     - `system.serving.endpoint_usage`, which captures token counts for each request to the endpoint.     - `system.serving.served_entities`, which stores metadata for each foundation model.     - See [Usage tracking table schemas](#usage-schema)   - Only account admins have permission to view or query the `served_entities` table or `endpoint_usage` table, even though the user that manages the endpoint must enable usage tracking. See [Grant access to system tables](<../../25_Administration/system_tables/_index.md>).   - The input and output token count are estimated as (`text_length`+1)/4 if the token count is not returned by the model. |
| Payload logging | Select **Enable inference tables** to automatically log requests and responses from your endpoint into Delta tables managed by Unity Catalog. | - - You must have Unity Catalog enabled and `CREATE TABLE` access in the specified catalog schema. See [Inference table schema for AI Gateway (legacy)](<../inference_tables_serving_endpoints/_index.md>).   - Payload logging data populates these tables less than an hour after querying the endpoint. See [Limitations](<../inference_tables_serving_endpoints/_index.md>) for latency expectations for custom model serving endpoints.   - Payloads larger than 1 MiB are not logged.   - The response payload aggregates the response of all of the returned chunks.   - Streaming is supported. In streaming scenarios, the response payload aggregates the response of returned chunks.   - Inference tables for [route optimized](<../../15_Machine_learning/route_optimization.md>) model serving endpoints are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). |
| [AI Guardrails](<../overview_serving_endpoints.md#define-guardrails>) | See [Configure AI Guardrails in the UI](#guardrails). | - - Guardrails prevent the model from interacting with unsafe and harmful content that is detected in model inputs and outputs.   - Output guardrails are not supported for embeddings models or for streaming. |
| Rate limits | Select **Rate limits** to manage and specify the number of queries per minute (QPM) or tokens per minute (TPM) that your endpoint can support.   - Rate limits only apply to users who have permission to query the endpoint. You can define *query-based* and *token-based* rate limits at different levels:   - Use the **Endpoint** field to specify the maximum QPM or TPM that the entire endpoint can handle. This limit applies to all traffic, regardless of the user.   - Use the **User (Default)** field to set a default per-user rate limit that applies to all users of the endpoint, unless a more specific, *custom rate limit* is defined.   - You can specify *custom rate limits* for:     - **Individual users or service principals**. These take priority over user group custom rate limits.     - **User groups**. This limit is a shared rate limit for all members of the group. | - - TPM rate limits cannot be applied to serving endpoints that serve custom models or agents.   - By default, there are no rate limits configured for users or the endpoint.   - A maximum of 20 rate limits and up to 5 group-specific rate limits can be specified on an endpoint.   - The endpoint rate limit is a global maximum. If this limit is exceeded, all requests to the endpoint are blocked, regardless of any user-specific or group-specific rate limits.   - If an endpoint, user, or service principal have both a query-based rate limit and token-based rate limit specified, the more restrictive rate limit is enforced.   - Custom rate limits override the User (Default) rate limit.     - If a user belongs to both a user-specific limit and a group-specific limit, the user-specific limit is enforced.     - If a user belongs to multiple user groups with different QPM or TPM rate limits, then the user is rate limited if they exceed all of the QPM rate limits or all of the TPM rate limits of their user groups. |
| Traffic splitting | In the **Served entities** section, specify the **percentage of traffic** you want to be routed to specific models. To configure traffic splitting on your endpoint programmatically, see [Serve multiple external models to an endpoint](<../../15_Machine_learning/serve_multiple_models_to_serving_endpoint.md#multiple-ext-models>). | - - To route all traffic to a specific model, set it to 100%.   - If you want to specify a fallback-only model, add that model to the endpoint and set its percentage of traffic to 0%.   - To load balance traffic across models and set up fallbacks, you can expect the following behavior:     - Requests are randomly split across the entities based on the assigned traffic percentages.     - If the request hits the first entity and fails, it falls back to the next entity in the order that the served entities were listed during endpoint creation or the most recent endpoint update.     - The traffic split does not influence the order of fallback attempts. |
| Fallbacks | Select **Enable fallbacks** in the AI Gateway section to send your request to other served models on the endpoint as a fallback. | - - If the initial request routed to a certain entity returns a `429` or `5XX` error, the request falls back to the next entity listed on the endpoint.   - The order in which requests are redirected to fallback served entities is based on the order the models are listed during endpoint creation or the most recent endpoint update. Traffic percentage does not influence the order of fallback attempts sent to served entities.   - Fallbacks are only supported for [external models](<../foundation_model_endpoints_legacy.md#external-model>).   - You must assign traffic percentages to other models served on the endpoint before you can enable fallbacks to external models.   - Any external model assigned 0% traffic functions exclusively as a fallback model.   - You can have a maximum of two fallbacks.   - Each entity is tried once in sequential order until the request succeeds. If all listed entities have been tried without success the request fails.   - The first successful or last failed request attempt and response are logged in both the usage tracking and payload logging tables. |

The following diagram shows a fallbacks example where,

- Three served entities are served on a model serving endpoint.
- The request is originally routed to *Served entity 3*.
- If the request returns a 200 response, the request was successful on *Served entity 3* and the request and its response are logged to the usage tracking and payload logging tables of the endpoint.
- If the request returns a 429 or 5xx error on *Served entity 3*, the request falls back to the next served entity on the endpoint, *Served entity 1*.
  - If the request returns a 429 or 5xx error on *Served entity 1*, the request falls back to the next served entity on the endpoint, *Served entity 2*.
  - If the request returns a 429 or 5xx error on *Served entity 2*, the request fails since this is the maximum number of fall back entities. The failed request and the response error are logged to the usage tracking and payload logging tables.

![Fallback diagram example](<../../_media/fallback_example_339854_d94b1d.png>)

### Configure AI Guardrails in the UI

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The following table shows how to configure [supported guardrails](<../overview_serving_endpoints.md#define-guardrails>).

| Guardrail | How to enable |
| --- | --- |
| Safety | Select **Safety** to enable safeguards to prevent your model from interacting with unsafe and harmful content. |
| Personally identifiable information (PII) detection | Select to **Block** or **Mask** PII data such as names, addresses, credit card numbers if such information is detected in endpoint requests and responses. Otherwise, select **None** for no PII detection to occur. |

![Configure AI Guardrail features](<../../_media/ai_guardrails_955501_d57220.png>)
