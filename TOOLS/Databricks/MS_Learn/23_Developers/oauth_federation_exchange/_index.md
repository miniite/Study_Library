---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_exchange"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with an identity provider token

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to securely call a Databricks REST API using a token from a federated identity provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-exchange); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to authenticate to Azure Databricks using a token issued by your organization’s identity provider.

Azure Databricks supports [OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html) to let you exchange a federated identity token for a Databricks OAuth token. With token federation, the Databricks CLI, SDKs, and other tools can automatically handle this exchange and manage access tokens for you.

The lifetime of each access token is derived from the lifetime of the federated token that you provide, which is most commonly one hour but can vary. The tools refresh tokens automatically as needed, so you don't need to manually request or rotate credentials.

## Sections (read in order)

1. [Authentication process + Configure your environment](<01_Authentication_process_Configure_y.md>)
2. [Implement a custom authorization provider](<02_Implement_a_custom_authorization_p.md>)
3. [Manually exchange a token](<03_Manually_exchange_a_token.md>)
