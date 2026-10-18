---
id: "TOOLS/Databricks/MS_Learn/23_Developers/aad_token_manual"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get Microsoft Entra ID tokens manually

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manually generate Microsoft Entra ID access tokens for users and service principals to authenticate with Databricks REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to manually generate Microsoft Entra ID access tokens for users and service principals to authenticate with Azure Databricks REST APIs. Manual token generation is an advanced technique.

Important

Databricks doesn't recommend manually creating Microsoft Entra ID tokens. They expire within one hour and require manual replacement. Instead, use tools or SDKs with [unified authentication](<../unified_auth.md>) to handle token management automatically.

Use [Azure Databricks managed service principals](<../../25_Administration/service_principals.md>) for most use cases. Only use Microsoft Entra ID managed service principals when you need to access Azure resources, as they require additional Microsoft Entra ID permissions.

## Sections (read in order)

1. [When to use manual token generation + Get tokens for users](<01_When_to_use_manual_token_generatio.md>)
2. [Get tokens for service principals](<02_Get_tokens_for_service_principals.md>)
3. [Use tokens with Databricks APIs](<03_Use_tokens_with_Databricks_APIs.md>)
4. [Refresh tokens](<04_Refresh_tokens.md>)
5. [Troubleshoot token issues](<05_Troubleshoot_token_issues.md>)
