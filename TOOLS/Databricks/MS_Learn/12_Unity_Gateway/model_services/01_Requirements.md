---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_services/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom model services - Requirements

[← overview](<_index.md>) · [Create a custom model service →](<02_Create_a_custom_model_service.md>) · section 1/7 of [Custom model services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Create and manage custom model services in Unity Catalog to route inference requests, configure fallbacks, grant access, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Unity Gateway is not supported on Azure Government.

- A Azure Databricks workspace in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- Unity Catalog enabled for your workspace. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
- To create a model service, you must have:
  - `USE CATALOG`, `USE SCHEMA`, and `CREATE SERVICE` on the catalog and schema where you create the model service.
  - `EXECUTE` on each model that the model service references as a destination.
  - `EXECUTE`, `USE CATALOG`, and `USE SCHEMA` on each [model provider](<../concepts.md#model-provider>) that the model service references as a destination.
  - `USE CATALOG`, `USE SCHEMA`, and `CREATE TABLE` on the catalog and schema where the inference table is created, if you enable inference logging.
