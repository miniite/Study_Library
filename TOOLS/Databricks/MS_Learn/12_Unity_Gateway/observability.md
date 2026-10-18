---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Gateway observability

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/observability)

<!-- explainer:start -->
> **From Microsoft Learn** - Find the right Unity Gateway observability surface: track usage and cost, inspect payloads, audit access, and track dependencies across every AI service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/observability](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway observability lets you monitor cost, usage, performance, and access for every AI service from one control plane, backed by Unity Catalog system tables. As teams adopt coding agents, copilots, and custom agents across the organization, it gets harder to see who accesses which models or tools, how much they cost, and whether endpoints are healthy. Because every request routes through Unity Gateway, you can answer those questions in one place.

Note

Access to these system tables requires both account and metastore admin roles by default. Admins can [manage access to system tables](<../25_Administration/system_tables/_index.md>) or publish the [AI Gateway usage dashboard](<usage_tracking/02_Built_in_usage_dashboard.md#built-in-usage-dashboard>) to share usage analysis without granting table access.

## Requirements

- A Azure Databricks workspace in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- The built-in Unity Gateway usage dashboard. An account admin can create it using **AI Gateway > Govern > Create Usage Dashboard**. See [Create built-in usage dashboard](<usage_tracking/_index.md>).

## Monitor cost

From the workspace UI, go to **AI Gateway > Govern > Usage Dashboard > Cost Analysis** to track dollar spend by endpoint, Azure Databricks-provided foundation model, or user over time. The built-in dashboard draws on usage and billing tables:

- [`system.ai_gateway.usage`](<usage_tracking/03_Usage_table_schema.md#usage-table-schema>) logs usage metrics such as token counts and requester details for every request routed through the gateway
- [`system.billing.usage`](<../25_Administration/billing/_index.md>) and [`system.billing.list_prices`](<../25_Administration/pricing.md>) track Azure Databricks consumption in Databricks units (DBUs) and list price respectively, which you can join to estimate foundation model spend (see [how to estimate foundation model spend](<track_cost_tutorial/_index.md>))
- [`system.ai_gateway.external_model_spend`](<cost_observability/02_External_models.md#external-model-spend-schema>) records estimated USD spend, aggregated hourly, for requests routed to external models through [model provider services](<model_provider_services.md>)

Note

External model spend is calculated from each provider's published prices, adjusted by any [price multiplier](<create_model_provider_services/07_Configure_features.md#configure-a-price-multiplier>) configured on the model provider service, and is informational only. See [External models](<cost_observability/02_External_models.md#external-models>).

To attribute spend along custom dimensions, use request or service tags to group cost by business unit, project, or any dimension your organization cares about (see [Track foundation model spend by user, team, or project](<track_cost_tutorial/_index.md>)).

See [Analyze Unity Gateway cost](<cost_observability/_index.md>).

## Monitor usage and performance

The Unity Gateway usage dashboard (**AI Gateway > Govern > Usage Dashboard**) tracks request volume, token consumption, and latency for all endpoints governed through the gateway. Each Model or MCP Service also has a built-in **Metrics** tab for health monitoring without leaving the Catalog Explorer UI. For deeper analysis, query the `system.ai_gateway.usage` table to analyze usage metrics like token counts, latency, requester, and request tags for every request routed through the gateway (see [the usage table schema](<usage_tracking/03_Usage_table_schema.md#usage-table-schema>)).

Note

Unity Gateway endpoints log to `system.ai_gateway.usage`, whereas [model serving endpoints (legacy)](<configure_ai_gateway_endpoints/_index.md>) log to `system.serving.endpoint_usage`.

Common uses:

- Monitor and optimize all your AI services from one place, across your AI stack
- Track coding agent adoption and model popularity across teams
- Identify the most active users, services, and models to spot optimization opportunities

See [Track model usage](<usage_tracking/_index.md>).

## Inspect requests and responses

Enable [inference tables](<inference_tables.md>) on a model service to log request and response payloads to a Unity Catalog table. Use inference tables to:

- Troubleshoot failed or unexpected responses
- Verify that guardrails are working, such as PII redaction
- Audit sensitive-data exposure

See [Log requests and responses to inference tables](<inference_tables.md>).

## Audit access

Query the [`system.access.audit`](<../25_Administration/audit_logs.md>) table to prove who accessed which AI service and when. To distinguish a human caller from an agent acting on their behalf, use the `run_by` and `run_as` fields in `identity_metadata`.

Common uses:

- Produce an access trail for compliance and regulatory reporting
- Distinguish a human caller from an agent acting on their behalf
- Maintain a central audit trail across the coding agents your teams use

See [Audit log system table reference](<../25_Administration/audit_logs.md>).

## Track dependencies

[Lineage](<../27_Unity_Catalog/data_lineage/_index.md>) tracks dependencies between foundation models and Model Services, as well as their downstream consumers. Use lineage to scope the impact of deprecating or changing a Model Service and notify its owners.

See [Lineage in Unity Catalog](<../27_Unity_Catalog/data_lineage/_index.md>).

## Additional resources

- [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>)
- [Track model usage](<usage_tracking/_index.md>)
- [Analyze Unity Gateway cost](<cost_observability/_index.md>)
- [Log requests and responses to inference tables](<inference_tables.md>)
- [Manage budgets for Unity Gateway](<budgets.md>)
