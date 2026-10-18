---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/track_cost_tutorial/01_Prerequisites_Step_1_See_which_use"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Track foundation model spend by user, team, or project - Prerequisites + Step 1: See which users are driving spend

[← overview](<_index.md>) · [Step 2: Set up usage and spend tracking by team or project →](<02_Step_2_Set_up_usage_and_spend_trac.md>) · section 1/5 of [Tutorial: Track foundation model spend by user, team, or project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Track foundation model spend with Unity Gateway: attribute cost by user across model services, then by team or project with service tags and request tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- One or more Unity Gateway model services with traffic. See [Create a custom model service](<../model_services/_index.md>) .
- The [billable usage system table](<../../25_Administration/billing/_index.md>) enabled for your account. See [Enable system tables](<../../25_Administration/system_tables/_index.md>).
- Access to the system tables listed above, which requires both account and metastore admin roles by default. See [Grant access to system tables](<../../25_Administration/system_tables/_index.md>).

Note

Dollar estimates in this tutorial are based on **list price**. They exclude negotiated discounts and billing credits. Use them for attribution and trend analysis, and your billing statement for reconciliation.

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query system.billing.usage for MODEL_SERVING records from the past 30 days where usage_metadata.ai_gateway.endpoint_name is set. Convert DBUs to list-price USD using system.billing.list_prices at the price effective for each record, break down by model service, destination model, and requesting user, and sort by cost.
```

Go to **AI Gateway > Govern > Usage Dashboard > [Cost Analysis](<../cost_observability/03_Observability.md#observability>)**, which breaks down spend by Databricks-provided or external provider model, endpoint, and user without writing SQL. The Top Users by Cost (USD) chart under Cost Breakdown ranks the top spenders.

Alternatively, query the system tables directly to see who is consuming the most and where. The table you query depends on the model type:

### Databricks-provided models

Query `system.billing.usage` and join `system.billing.list_prices` to convert DBU usage to dollars. The `identity_metadata.run_by` field identifies the principal that issued each request:

```sql
SELECT
 u.usage_metadata.ai_gateway.endpoint_name AS model_service_name,
 u.usage_metadata.ai_gateway.destination_model AS destination_model,
 u.identity_metadata.run_by AS run_by,
 SUM(u.usage_quantity * lp.pricing.effective_list.default) AS list_cost_usd
FROM system.billing.usage u
JOIN system.billing.list_prices lp
 ON  u.sku_name  = lp.sku_name
 AND u.cloud     = lp.cloud
 AND u.usage_unit = lp.usage_unit
 AND u.usage_end_time >= lp.price_start_time
 AND (lp.price_end_time IS NULL OR u.usage_end_time < lp.price_end_time)
WHERE u.billing_origin_product = 'MODEL_SERVING'
 AND u.usage_metadata.ai_gateway.endpoint_name IS NOT NULL
 AND u.identity_metadata.run_by IS NOT NULL
 AND u.usage_unit = 'DBU'
 AND lp.currency_code = 'USD'
 AND u.usage_date >= current_date() - INTERVAL 30 DAYS
GROUP BY model_service_name, destination_model, run_by
ORDER BY list_cost_usd DESC;
```

### External models

For requests routed to external providers through [model provider services](<../model_provider_services.md>), Azure Databricks estimates cost in USD from token usage and the provider's published prices, adjusted by any [price multiplier](<../create_model_provider_services/07_Configure_features.md#configure-a-price-multiplier>) configured on the model provider service. This query returns the same breakdown as the Azure Databricks-provided query for model provider services:

```sql
SELECT
  usage_metadata.endpoint_name AS model_provider_service_name,
  identity_metadata.run_by AS run_by,
  SUM(usage_quantity) AS estimated_provider_cost_usd
FROM system.ai_gateway.external_model_spend
WHERE identity_metadata.run_by IS NOT NULL
  AND usage_start_time >= current_timestamp() - INTERVAL 30 DAYS
GROUP BY run_by, model_provider_service_name
ORDER BY estimated_provider_cost_usd DESC;
```
