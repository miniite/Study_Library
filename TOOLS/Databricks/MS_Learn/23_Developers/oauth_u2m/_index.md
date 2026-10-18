---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_u2m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize user access to Azure Databricks with OAuth

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up OAuth user account authorization for Azure Databricks APIs, SDKs, and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to authorize user access to Azure Databricks resources when using the Databricks CLI or Azure Databricks REST APIs.

Azure Databricks uses [OAuth 2.0](https://auth0.com/intro-to-iam/what-is-oauth-2) as the preferred protocol for user authorization and authentication outside of the UI. Unified client authentication automates token generation and refresh. After a user signs in and grants consent, OAuth issues an access token for the CLI, SDK, or other tool to use on the user’s behalf. Each access token is valid for one hour, after which a new token is automatically requested.

In this page, **authorization** refers to using OAuth to grant access to Azure Databricks resources, while **authentication** refers to validating credentials through access tokens.

For more high-level details, see [Authorize access to Azure Databricks resources](<../auth.md>).

## Sections (read in order)

1. [Ways to authorize access to Azure Databricks resources + Automatic authorization with unified authentication](<01_Ways_to_authorize_access_to_Azure.md>)
2. [Manually generate OAuth U2M access tokens](<02_Manually_generate_OAuth_U2M_access.md>)
3. [Manage your OAuth consent](<03_Manage_your_OAuth_consent.md>)
