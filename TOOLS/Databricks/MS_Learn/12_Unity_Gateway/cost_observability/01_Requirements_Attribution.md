---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/cost_observability/01_Requirements_Attribution"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Unity Gateway cost - Requirements + Attribution

[← overview](<_index.md>) · [External models →](<02_External_models.md>) · section 1/4 of [Analyze Unity Gateway cost](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Unity Gateway cost observability provides spend attribution, dashboard-based cost analysis, and SQL-based analysis using billing records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/cost-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Unity Gateway enabled for your account.
- A Azure Databricks workspace in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).
- The [billable usage system table](<../../25_Administration/billing/_index.md>) enabled for your account. See [Enable system tables](<../../25_Administration/system_tables/_index.md>).

Unity Gateway provides cost attribution through the billable usage system table (`system.billing.usage`).

Unity Gateway enriches `MODEL_SERVING` billing records in `system.billing.usage` with service-specific metadata, so you can attribute Azure Databricks cost to the associated services, target models, principals, and service tags. For the complete schema and field definitions, see the [Billing usage system table reference](<../../25_Administration/billing/_index.md>).

The billable usage system table includes cost attribution for Azure Databricks-hosted models. For external model spend, see [External models](#external-models).

For requests served through a Unity Gateway model service, Azure Databricks populates the following fields on `MODEL_SERVING` records in `system.billing.usage`:

| Field | Description |
| --- | --- |
| `usage_metadata.ai_gateway.endpoint_name` | The name of the Unity Gateway model service that received the request. This is the Unity Catalog fully qualified name, in the form `<catalog>.<schema>.<modelservice>`. |
| `usage_metadata.ai_gateway.endpoint_id` | The ID of the Unity Gateway model service. |
| `usage_metadata.ai_gateway.destination_model` | The destination model that handled the request, for example `GPT-5.2`. |
| `usage_metadata.ai_gateway.destination_id` | The ID of the target that handled the request. |
| `identity_metadata.run_by` | The user or service principal that issued the request. |
| `custom_tags` | Service tags configured on the Unity Gateway model service, such as `team` or `cost_center`. |

Unity Gateway populates these fields for both real-time and batch inference requests routed through it.
