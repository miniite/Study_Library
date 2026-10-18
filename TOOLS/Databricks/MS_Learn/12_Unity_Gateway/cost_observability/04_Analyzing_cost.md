---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/cost_observability/04_Analyzing_cost"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Unity Gateway cost - Analyzing cost

[← Observability](<03_Observability.md>) · [overview ↑](<_index.md>) · section 4/4 of [Analyze Unity Gateway cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Unity Gateway cost observability provides spend attribution, dashboard-based cost analysis, and SQL-based analysis using billing records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query system.billing.usage to show AI Gateway DBU cost for the past 30 days, broken down by usage_metadata.ai_gateway.endpoint_name, destination model, and requesting user. Filter to MODEL_SERVING records. Show top 10 in each.
```

### Databricks-hosted models

The following queries analyze cost for Azure Databricks-hosted models in `system.billing.usage`. Cost can be broken down by model service, target model, and principal.

**By model service**

```sql
SELECT
  usage_metadata.ai_gateway.endpoint_name AS endpoint_name,
  SUM(usage_quantity) AS dbus
FROM system.billing.usage
WHERE billing_origin_product = 'MODEL_SERVING'
  AND usage_metadata.ai_gateway.endpoint_name IS NOT NULL
  AND usage_unit = 'DBU'
  AND usage_date >= current_date() - INTERVAL 30 DAYS
GROUP BY endpoint_name
ORDER BY dbus DESC;
```

**By destination model**

```sql
SELECT
  usage_metadata.ai_gateway.destination_model AS destination_model,
  SUM(usage_quantity) AS dbus
FROM system.billing.usage
WHERE billing_origin_product = 'MODEL_SERVING'
  AND usage_metadata.ai_gateway.endpoint_name IS NOT NULL
  AND usage_unit = 'DBU'
  AND usage_date >= current_date() - INTERVAL 30 DAYS
GROUP BY destination_model
ORDER BY dbus DESC;
```

**By user or service principal**

```sql
SELECT
  identity_metadata.run_by AS run_by,
  SUM(usage_quantity) AS dbus
FROM system.billing.usage
WHERE billing_origin_product = 'MODEL_SERVING'
  AND usage_metadata.ai_gateway.endpoint_name IS NOT NULL
  AND identity_metadata.run_by IS NOT NULL
  AND usage_unit = 'DBU'
  AND usage_date >= current_date() - INTERVAL 30 DAYS
GROUP BY run_by
ORDER BY dbus DESC;
```

### External models

The following queries analyze external model spend in `system.ai_gateway.external_model_spend`. Spend can be broken down by model provider service, target model, and request tags.

**By model provider service**

```sql
SELECT
  usage_metadata.endpoint_name AS model_provider_service,
  SUM(usage_quantity) AS usd
FROM system.ai_gateway.external_model_spend
WHERE usage_start_time >= current_timestamp() - INTERVAL 30 DAYS
GROUP BY model_provider_service
ORDER BY usd DESC;
```

**By destination model**

```sql
SELECT
  usage_metadata.model AS destination_model,
  SUM(usage_quantity) AS usd
FROM system.ai_gateway.external_model_spend
WHERE usage_start_time >= current_timestamp() - INTERVAL 30 DAYS
GROUP BY destination_model
ORDER BY usd DESC;
```

**By user or service principal**

```sql
SELECT
  identity_metadata.run_by AS run_by,
  SUM(usage_quantity) AS usd
FROM system.ai_gateway.external_model_spend
WHERE usage_start_time >= current_timestamp() - INTERVAL 30 DAYS
GROUP BY run_by
ORDER BY usd DESC;
```

**By request tag**

To attach request tags to your queries, see [Request tagging](<../request_tagging.md>).

```sql
SELECT
  custom_tags.request_tags['team'] AS team,
  SUM(usage_quantity) AS usd
FROM system.ai_gateway.external_model_spend
WHERE usage_start_time >= current_timestamp() - INTERVAL 30 DAYS
GROUP BY team
ORDER BY usd DESC;
```

### Limitations

- Spend attribution for Azure Databricks-hosted models applies to `MODEL_SERVING` records in `system.billing.usage`.
- For model services with multiple destinations, such as traffic splitting or fallbacks, `ai_gateway.destination_model` and `ai_gateway.destination_id` identify the destination that ultimately served the request.
- External model spend is supported only for [model provider services](<../model_provider_services.md>) in Unity Catalog.
- External model spend tracking is not currently supported for the **Custom** provider. Azure Databricks estimates spend from each provider's published prices, which are not available for custom endpoints.
