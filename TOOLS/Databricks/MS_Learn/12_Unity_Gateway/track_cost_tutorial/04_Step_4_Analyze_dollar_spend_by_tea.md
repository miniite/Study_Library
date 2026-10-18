---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/track_cost_tutorial/04_Step_4_Analyze_dollar_spend_by_tea"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Track foundation model spend by user, team, or project - Step 4: Analyze dollar spend by team or project

[← Step 3: Analyze usage by team or project](<03_Step_3_Analyze_usage_by_team_or_pr.md>) · [Step 5: Analyze cost per token by team or project →](<05_Step_5_Analyze_cost_per_token_by_t.md>) · section 4/5 of [Tutorial: Track foundation model spend by user, team, or project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Track foundation model spend with Unity Gateway: attribute cost by user across model services, then by team or project with service tags and request tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query system.billing.usage for MODEL_SERVING records from the past 30 days where usage_metadata.ai_gateway.endpoint_name is set. Convert DBUs to list-price USD using system.billing.list_prices at the price effective for each record, group by the 'team' service tag in custom_tags, and sort by cost.
```

With tags in place, attribute spend in USD to a team or project. To group spend by tag without writing SQL, go to **AI Gateway > Govern > Usage Dashboard > [Cost Analysis](<../cost_observability/03_Observability.md#observability>)** and use the **Tag-based Cost Analysis** section. Filter by endpoint tag or request tag to see **Cost by Endpoint Tag Groups** and **Estimated Cost by Request Tag Groups**.

To attribute spend with SQL, the table you query depends on the model type:

### Databricks-provided models

Service tags propagate to the `custom_tags` field in `system.billing.usage`, so you can attribute list-price spend in USD to a team the same way you ranked users in Step 1. Join `system.billing.list_prices` to convert DBU usage to dollars:

```sql
SELECT
  u.custom_tags['team'] AS team,
  SUM(u.usage_quantity * lp.pricing.effective_list.default) AS list_cost_usd
FROM system.billing.usage u
JOIN system.billing.list_prices lp
  ON  u.sku_name   = lp.sku_name
  AND u.cloud      = lp.cloud
  AND u.usage_unit = lp.usage_unit
  AND u.usage_end_time >= lp.price_start_time
  AND (lp.price_end_time IS NULL OR u.usage_end_time < lp.price_end_time)
WHERE u.billing_origin_product = 'MODEL_SERVING'
  AND u.usage_metadata.ai_gateway.endpoint_name IS NOT NULL
  AND u.custom_tags['team'] IS NOT NULL
  AND u.usage_unit = 'DBU'
  AND lp.currency_code = 'USD'
  AND u.usage_date >= current_date() - INTERVAL 30 DAYS
GROUP BY team
ORDER BY list_cost_usd DESC;
```

### External models

For [external models](<../cost_observability/02_External_models.md#external-models>), `system.ai_gateway.external_model_spend` already records estimated cost in USD and includes both service tags and request tags in `custom_tags`, so you can group by `custom_tags.request_tags` to attribute spend across services by project or team:

```sql
SELECT
  custom_tags.request_tags['team'] AS team,
  SUM(usage_quantity) AS estimated_provider_cost_usd
FROM system.ai_gateway.external_model_spend
WHERE custom_tags.request_tags['team'] IS NOT NULL
  AND usage_date >= current_date() - INTERVAL 30 DAYS
GROUP BY team
ORDER BY estimated_provider_cost_usd DESC;
```
