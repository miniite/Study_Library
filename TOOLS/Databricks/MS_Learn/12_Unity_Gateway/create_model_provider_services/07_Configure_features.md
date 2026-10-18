---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/07_Configure_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Configure features

[← Grant access to a model provider service](<06_Grant_access_to_a_model_provider_s.md>) · [Configure endpoint routes for a custom provider →](<08_Configure_endpoint_routes_for_a_cu.md>) · section 7/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because a model provider service routes through Unity Gateway, apply the same governance and observability features you use for other Unity Gateway traffic:

- **Inference logging.** Log requests and responses to a Unity Catalog table. See [Log requests and responses to inference tables](<../inference_tables.md>).
- **Rate limits.** Cap queries per minute to manage capacity and cost. See [Apply rate limits to model and MCP services](<../rate_limits.md>).
- **Service policies.** Govern the content of each interaction, such as blocking unsafe content or redacting sensitive data, by attaching a service policy. See [Service policies for AI securables](<../../27_Unity_Catalog/service_policies/_index.md>) and [Create and attach a service policy](<../../27_Unity_Catalog/create_service_policy/_index.md>).

### Configure a price multiplier

By default, Azure Databricks estimates external model spend using the provider's published list prices. If your provider pricing differs, configure a price multiplier to reflect discounts or margins. For example, `0.8` uses 80% of the list price, while `1.2` uses 120%.

1. Create a model provider service, or open an existing model provider service in Catalog Explorer or **AI Gateway** and click **Edit**.
2. Expand **Advanced options**.
3. Enter a **Price multiplier**.
4. Click **Create** or **Save**.

![Price multiplier field under Advanced options in the Create model provider service dialog](<../../_media/model_provider_service_price_multiplier_e78ef2.png>)

The multiplier applies to all models available through the model provider service. Computed spend in `system.ai_gateway.external_model_spend` reflects the configured multiplier. Changes apply to requests made after the configuration takes effect; earlier requests remain estimated using the list price or the previously configured multiplier.

A configured multiplier displays a **Custom Pricing** tag. Adjusted prices have a dotted underline in pricing tables. Hover over an adjusted price to compare the adjusted price with the provider's list price.
