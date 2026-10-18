---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_m2m/01_Ways_to_authorize_a_service_princi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize service principal access to Azure Databricks with OAuth - Ways to authorize a service principal

[← overview](<_index.md>) · [Authenticate as a service principal using OAuth OBO →](<02_Authenticate_as_a_service_principa.md>) · section 1/6 of [Authorize service principal access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to set up OAuth authentication and authorization for Databricks on your cloud account with a Databricks service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports the following ways to authorize a service principal:

- **Machine-to-machine (M2M) OAuth with a client secret:** Use this for unattended workloads. See [Authorize with OAuth M2M using a client ID and secret](#oauth-m2m-secret). You can authorize in one of the following ways:

  - **Automatic (recommended):** Use [unified authentication](<../unified_auth.md>) with supported tools and SDKs, such as the Azure Databricks Terraform SDK. This approach handles token generation and refresh automatically, and is ideal for automation or other unattended workloads.
  - **Manual:** Exchange the service principal's client ID and secret for an access token using the OAuth client credentials grant. Use this method if your tool or API doesn’t support unified authentication. You may need to build your own token refresh mechanism for your application. For details, see [Manually generate OAuth M2M access tokens](#oauth-m2m-manual).
- **OAuth on-behalf-of (OBO):** Act as a service principal you manage through the standard user-to-machine (U2M) OAuth flow, without an OAuth secret. Use this for interactive access when a person drives the session. See [Authenticate as a service principal using OAuth OBO](#oauth-obo).

## Prerequisites

Before you configure OAuth, perform the following steps:

1. Create a Azure Databricks service principal. See  [Add service principals to your account](<../../25_Administration/manage_service_principals/_index.md>).
2. Go to the **Configuration** tab for the service principal and select the entitlements it should have for this workspace.
3. Go to the **Permissions** tab and grant access to any Azure Databricks users, service principals, and groups that you want to manage and use this service principal. See [Who can manage and use service principals?](<../../25_Administration/service_principals.md#manage-sp-permissions>).
