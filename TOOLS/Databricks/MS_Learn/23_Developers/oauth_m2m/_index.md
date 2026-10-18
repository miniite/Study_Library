---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_m2m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize service principal access to Azure Databricks with OAuth

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up OAuth authentication and authorization for Databricks on your cloud account with a Databricks service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to authorize access to Azure Databricks resources as a service principal. Use machine-to-machine (M2M) OAuth for unattended processes, such as automated CLI commands or REST API calls made from scripts or applications. Use OAuth on-behalf-of (OBO) to act as a service principal interactively, without an OAuth secret.

Azure Databricks uses [OAuth 2.0](https://auth0.com/intro-to-iam/what-is-oauth-2) as the preferred protocol for service principal authorization and authentication outside of the UI. Unified client authentication automates token generation and refresh. When a service principal signs in and is granted consent, OAuth issues an access token for the CLI, SDK, or other tool to use on its behalf. Each access token is valid for one hour, after which a new token is automatically requested.

In this page, **authorization** refers to using OAuth to grant a service principal access to Azure Databricks resources, while **authentication** refers to validating credentials through access tokens.

For more high-level details, see [Authorize access to Azure Databricks resources](<../auth.md>).

Note

This page covers OAuth M2M and OAuth on-behalf-of (OBO) authentication for Databricks-managed service principals. If you use Microsoft Entra-managed service principals, see [Authenticate with Microsoft Entra service principals](<../azure_sp/_index.md>).

## Sections (read in order)

1. [Ways to authorize a service principal](<01_Ways_to_authorize_a_service_princi.md>)
2. [Authenticate as a service principal using OAuth OBO](<02_Authenticate_as_a_service_principa.md>)
3. [Authorize with OAuth M2M using a client ID and secret - Step 1: Create an OAuth secret](<03_Authorize_with_OAuth_M2M_using_a_c.md>)
4. [Authorize with OAuth M2M using a client ID and secret - Step 2: Use OAuth authorization](<04_Authorize_with_OAuth_M2M_using_a_c.md>)
5. [Authorize with OAuth M2M using a client ID and secret - Manually generate OAuth M2M access tokens](<05_Authorize_with_OAuth_M2M_using_a_c.md>)
6. [Troubleshoot OAuth M2M authentication](<06_Troubleshoot_OAuth_M2M_authenticat.md>)
