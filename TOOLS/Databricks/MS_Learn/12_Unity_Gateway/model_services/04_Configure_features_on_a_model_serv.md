---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_services/04_Configure_features_on_a_model_serv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom model services - Configure features on a model service

[← Grant access to a model service](<03_Grant_access_to_a_model_service.md>) · [Update a model service →](<05_Update_a_model_service.md>) · section 4/7 of [Custom model services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Create and manage custom model services in Unity Catalog to route inference requests, configure fallbacks, grant access, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure rate limits, inference logging, and guardrails implemented with [service policies](<../../27_Unity_Catalog/service_policies/_index.md>) on the model service from the Unity Gateway UI. See:

- [Apply rate limits to model and MCP services](<../rate_limits.md>)
- [Log requests and responses to inference tables](<../inference_tables.md>)

### Inference logging

When you enable inference logging, Azure Databricks creates a new, empty Unity Catalog table with a predefined schema at the location you specify. Note the following:

- You must have `USE CATALOG`, `USE SCHEMA`, and `CREATE TABLE` on the target catalog and schema.
- The creator of the model service is the owner of the inference table. No other users have access unless you grant it.
- If a table already exists at the specified location, creating the model service fails.
- The inference table has an independent lifecycle from the model service. If you drop the table, the model service keeps working but stops logging.

For more about inference tables, see [Log requests and responses to inference tables](<../inference_tables.md>).
