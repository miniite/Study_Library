---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/06_Data_protection_and_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - Data protection and authentication

[← Requirements](<05_Requirements.md>) · [Resource and data size limits →](<07_Resource_and_data_size_limits.md>) · section 6/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks implements the following security controls to protect your data:

- Every customer request to AI Search is logically isolated, authenticated, and authorized.
- AI Search encrypts all data at rest (AES-256) and in transit (TLS 1.2+).

AI Search supports two modes of authentication, service principals and personal access tokens (PATs). For production applications, Databricks recommends that you use service principals, which can have a per-query performance up to 100 msec faster relative to personal access tokens.

- Service principal token. An admin can generate a service principal token and pass it to the SDK or API. See [use service principals](<../../25_Administration/service_principals.md>). For production use cases, Databricks recommends using a service principal token.

  ```python
  # Pass in a service principal
  vsc = AISearchClient(workspace_url="...",
          service_principal_client_id="...",
          service_principal_client_secret="..."
          )
  ```
- Personal access token. You can use a personal access token to authenticate with AI Search. See [personal access authentication token](<../../23_Developers/pat/_index.md>). If you use the SDK in a notebook environment, the SDK automatically generates a PAT token for authentication.

  ```python
  # Pass in the PAT token
  client = AISearchClient(workspace_url="...", personal_access_token="...")
  ```

[Customer Managed Keys (CMK)](<../../26_Security_compliance/customer_managed_keys.md>) are supported on endpoints created on or after May 8, 2024.

## Monitor usage and costs

For information about monitoring usage and costs associated with AI Search indexes and endpoints, see [AI Search cost management guide](<../cost_management.md>).

You can also query usage by usage policy. See [AI Search usage policies](<../budget_policies.md>).
