---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom model services

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Create and manage custom model services in Unity Catalog to route inference requests, configure fallbacks, grant access, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A [model service](<../concepts.md#model-service>) is an endpoint that translates and routes inference requests to one or more models, with [traffic splitting and fallbacks](<../configure_traffic_splitting.md>). It supports [real-time requests](<../query_model_services.md>), plus [batch inference](<../query_model_services.md#ai-query>).

Create a custom model service for use cases such as:

- **A model-agnostic endpoint for an application.** Give a customer-support assistant a service named `production.ai.support-assistant`. Change the underlying model without changing the name the application calls.
- **Custom routing and fallbacks.** Use [traffic splitting](<../configure_traffic_splitting.md>) to send 10% of traffic to a new model before a broader rollout, or configure a backup destination for failed requests.
- **A budget for one workload.** Tag a service with `project=support-assistant` and scope a [monthly budget](<../budgets.md>) to that tag, with an alert at $1,000 of spend.
- **Access controls for a team.** Grant the legal team and its application service principals [access](#grant-access-to-a-model-service) to a `legal-review` service, and use separate services for other teams.
- **Rate limits for a workload.** Configure a test service for 100 requests per minute and a production service for 1,000 requests per minute using [service rate limits](<../rate_limits.md>).
- **Separate monitoring and logs.** Send a support assistant's requests and responses to a dedicated [inference table](<../inference_tables.md>) so its traffic can be inspected separately from coding-agent traffic.

To query a Azure Databricks-served foundation model without creating a service, use a [system-provided model service](<../foundation_model_overview/02_Use_a_model.md#system-provided-model-services>) in `system.ai`.

A service can route to Azure Databricks-served models, using [pay-per-token](<../foundation_model_apis.md#token-foundation-apis>) or [provisioned throughput](<../foundation_model_apis.md#throughput>), or to external models through a [model provider](<../concepts.md#model-provider>). You can mix these destinations in one service.

Custom model services are Unity Catalog securables. Callers invoke them by their fully qualified name, `catalog.schema.name`, across workspaces or from outside Azure Databricks. See [Governance and privileges](#privileges).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a custom model service](<02_Create_a_custom_model_service.md>)
3. [Grant access to a model service](<03_Grant_access_to_a_model_service.md>)
4. [Configure features on a model service](<04_Configure_features_on_a_model_serv.md>)
5. [Update a model service](<05_Update_a_model_service.md>)
6. [Delete a model service](<06_Delete_a_model_service.md>)
7. [Governance and privileges](<07_Governance_and_privileges.md>)
