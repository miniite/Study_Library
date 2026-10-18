---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/cost_observability/02_External_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Unity Gateway cost - External models

[← Requirements + Attribution](<01_Requirements_Attribution.md>) · [Observability →](<03_Observability.md>) · section 2/4 of [Analyze Unity Gateway cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Unity Gateway cost observability provides spend attribution, dashboard-based cost analysis, and SQL-based analysis using billing records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For requests routed to external models through [model provider services](<../model_provider_services.md>) in Unity Catalog, Azure Databricks computes the estimated USD spend for each request from its token usage and the external provider's published prices, adjusted by any [price multiplier](<../create_model_provider_services/07_Configure_features.md#configure-a-price-multiplier>) configured on the model provider service. Spend is aggregated hourly and recorded in the `system.ai_gateway.external_model_spend` system table. Use this table to analyze external model spend by model provider service, target model, and requesting principal.

Note

External model spend is provided for informational purposes only. These estimates might not reflect your final provider invoice, and Azure Databricks is not liable for discrepancies in third-party billing.

### External model spend schema

The `system.ai_gateway.external_model_spend` table has the following schema:

| Column name | Type | Description |
| --- | --- | --- |
| `record_id` | STRING | A unique identifier for the aggregated spend record. |
| `account_id` | STRING | The account ID. |
| `workspace_id` | STRING | The ID of the workspace where the model provider service is configured. |
| `usage_date` | DATE | The date of the usage record, derived from `usage_start_time`. |
| `usage_start_time` | TIMESTAMP | The start of the hourly aggregation window, in UTC. |
| `usage_end_time` | TIMESTAMP | The end of the hourly aggregation window, in UTC. |
| `ingestion_date` | DATE | The date the record was ingested into the table. |
| `usage_metadata` | STRUCT | Metadata about the external model usage, including `provider`, `model`, `endpoint_id`, `endpoint_name`, `destination_id`, and `destination_name`. |
| `custom_tags` | STRUCT | User-provided tags for cost attribution, including `endpoint_tags` and `request_tags`. |
| `usage_unit` | STRING | The unit of measurement for `usage_quantity`. Always `USD`. |
| `usage_quantity` | DECIMAL | The estimated cost, in `usage_unit`, for the aggregation window. |
| `pricing_metadata` | STRUCT | Metadata about the pricing applied, including `service_tier` and `long_context`. |
| `identity_metadata` | STRUCT | Identity of the requester, including `run_by` and `run_as`. |
