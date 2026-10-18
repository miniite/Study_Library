---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/track_cost_tutorial/05_Step_5_Analyze_cost_per_token_by_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Track foundation model spend by user, team, or project - Step 5: Analyze cost per token by team or project

[← Step 4: Analyze dollar spend by team or project](<04_Step_4_Analyze_dollar_spend_by_tea.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Track foundation model spend by user, team, or project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Track foundation model spend with Unity Gateway: attribute cost by user across model services, then by team or project with service tags and request tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/track-cost-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query system.billing.usage and system.ai_gateway.usage for the past 30 days to show list-price USD per million tokens by model service, destination model, and the 'team' service tag. Convert DBUs to dollars using system.billing.list_prices at the price effective for each record, and join the two tables on usage date.
```

Total spend tells you where the budget went, but not whether you're paying a fair rate for it. Tracking inference spend as cost per 1M tokens lets you compare destination models, spot regressions after a routing change, or justify moving traffic to a cheaper model. Join the cost table to `system.ai_gateway.usage` on the model service, destination model, and team. Both tabs group by the `team` service tag, so the results line up with Step 3:

### Databricks-provided models

Aggregate list-price spend and tokens over the full window, then join on the model service, destination model, and team. Join `system.billing.list_prices` to convert DBU usage to dollars:

```sql
WITH cost AS (
  SELECT
    u.usage_metadata.ai_gateway.endpoint_name AS endpoint_name,
    u.usage_metadata.ai_gateway.destination_model AS destination_model,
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
  GROUP BY ALL
),
tokens AS (
  SELECT
    endpoint_name,
    destination_model,
    endpoint_tags['team'] AS team,
    SUM(total_tokens) AS total_tokens
  FROM system.ai_gateway.usage
  WHERE endpoint_tags['team'] IS NOT NULL
    AND endpoint_name IS NOT NULL
    AND event_time >= current_timestamp() - INTERVAL 30 DAYS
  GROUP BY ALL
)
SELECT
  c.endpoint_name,
  c.destination_model,
  c.team,
  c.list_cost_usd,
  t.total_tokens,
  1000000 * c.list_cost_usd / NULLIF(t.total_tokens, 0) AS list_cost_usd_per_1m_tokens
FROM cost c
JOIN tokens t
  ON  c.endpoint_name     = t.endpoint_name
  AND c.destination_model = t.destination_model
  AND c.team              = t.team
ORDER BY list_cost_usd_per_1m_tokens DESC;
```

### External models

Aggregate spend and tokens over the full window, then join on the model provider service, destination model, and team. Both tables cover the same requests, so a period-level total doesn't need a time key in the join:

```sql
WITH spend AS (
  SELECT
    usage_metadata.endpoint_name AS endpoint_name,
    usage_metadata.model AS destination_model,
    custom_tags.endpoint_tags['team'] AS team,
    SUM(usage_quantity) AS estimated_provider_cost_usd
  FROM system.ai_gateway.external_model_spend
  WHERE custom_tags.endpoint_tags['team'] IS NOT NULL
    AND usage_date >= current_date() - INTERVAL 30 DAYS
  GROUP BY ALL
),
tokens AS (
  SELECT
    endpoint_name,
    destination_model,
    endpoint_tags['team'] AS team,
    SUM(total_tokens) AS total_tokens
  FROM system.ai_gateway.usage
  WHERE endpoint_tags['team'] IS NOT NULL
    AND destination_model IS NOT NULL
    AND event_time >= current_timestamp() - INTERVAL 30 DAYS
  GROUP BY ALL
)
SELECT
  s.endpoint_name,
  s.destination_model,
  s.team,
  s.estimated_provider_cost_usd,
  t.total_tokens,
  1000000 * s.estimated_provider_cost_usd / NULLIF(t.total_tokens, 0) AS estimated_cost_usd_per_1m_tokens
FROM spend s
JOIN tokens t
  ON  s.endpoint_name     = t.endpoint_name
  AND s.destination_model = t.destination_model
  AND s.team              = t.team
ORDER BY estimated_cost_usd_per_1m_tokens DESC;
```

If you are using request tags for team attribution, replace `custom_tags.endpoint_tags['team']` with `custom_tags.request_tags['team']`, and `endpoint_tags['team']` with `request_tags['team']` in the token rollup.

Note

Unity Gateway doesn't record token usage for non-streaming, non-embedding responses larger than 1 MiB, so cost per token can read high where those responses are common. Compare rates within a workload rather than across unrelated ones.

## Next steps

- [Unity Gateway observability](<../observability.md>)
- [Track model usage](<../usage_tracking/_index.md>)
- [Manage budgets for Unity Gateway](<../budgets.md>)
