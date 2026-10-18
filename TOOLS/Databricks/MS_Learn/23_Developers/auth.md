---
id: "TOOLS/Databricks/MS_Learn/23_Developers/auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize access to Azure Databricks resources

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to authorize access to Databricks resources through the Databricks CLI or APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to authorize access to Azure Databricks resources using the Databricks CLI and REST APIs. It describes different authorization methods, when to use them, and how to configure authentication for your use case.

To access Azure Databricks resources with the CLI or REST APIs, you must authenticate using a Azure Databricks account with appropriate permissions. Your Azure Databricks administrator or a user with administrator privileges configures the account.

## Account and API types

There are two types of accounts that you can use for authentication:

- **User account:** For interactive CLI commands and API calls.
- **Service principal:** For automated CLI commands and API calls without human interaction.

You can use an MS Entra service principal to authorize access to your Azure Databricks account or workspace. See [Authenticate with Microsoft Entra service principals](<azure_sp/_index.md>). However, Databricks recommends using a Databricks service principal with OAuth, as its access tokens are more robust for Databricks-only authorization.

Azure Databricks has two types of APIs that require different authentication approaches:

- **Account-level APIs:** Available to account owners and admins, hosted on the account console URL. See [account-level APIs](https://docs.databricks.com/api/account).
- **Workspace-level APIs:** Available to workspace users and admins, hosted at workspace URLs. See [workspace-level APIs](https://docs.databricks.com/api/workspace).

## Authorization methods

Choose the authorization method that best fits your use case. Azure Databricks tools and SDKs support multiple authorization methods, so you can select the most appropriate one for your scenario.

| Method | Description | Use case |
| --- | --- | --- |
| [Databricks OAuth token federation](<oauth_federation.md>) (Recommended) | OAuth tokens from your identity provider for users or service principals. | Enables you to authenticate to Azure Databricks without managing Databricks secrets. |
| [Databricks OAuth for service principals](<oauth_m2m/_index.md>) | Short-lived OAuth tokens for service principals. | Unattended, automated, and CI/CD workflows that use machine-to-machine (M2M) OAuth with a client secret. For interactive access as a service principal without a secret, use OAuth on-behalf-of (OBO), in Beta. See [Authenticate as a service principal using OAuth OBO](<oauth_m2m/_index.md>). |
| [OAuth for users (OAuth U2M)](<oauth_u2m/_index.md>) | Short-lived OAuth tokens for users. | Attended authentication scenario, where you use your web browser to authenticate with Azure Databricks in real time, when prompted. |
| [Azure managed service identity authorization](<azure_mi/_index.md>) | Microsoft Entra ID tokens for Azure managed identities. | Use only with Azure resources that support managed identities, such as Azure virtual machines. |
| [Microsoft Entra ID service principal authorization](<azure_sp/_index.md>) | Microsoft Entra ID tokens for Microsoft Entra ID service principals. | Use only with Azure resources that support Microsoft Entra ID tokens and do not support managed identities, such as Azure DevOps. |
| [Azure CLI authorization](<azure_cli/_index.md>) | Microsoft Entra ID tokens for users or Microsoft Entra ID service principals. | Use to authorize access to Azure resources and Azure Databricks using the Azure CLI. |
| [Microsoft Entra ID user authorization](<aad_token_manual/_index.md>) | Microsoft Entra ID tokens for users. | Use only with Azure resources that only support Microsoft Entra ID tokens. Databricks does not recommend that you create Microsoft Entra ID tokens for Azure Databricks users manually. |

## Unified authentication

[Azure Databricks unified authentication](<unified_auth.md>) provides a consistent way to configure authentication across all supported tools and SDKs. This approach uses standard environment variables and configuration profiles to store credential values, so you can run CLI commands or call APIs without repeatedly configuring authentication.

Unified authentication handles account types differently:

- **User authorization:** OAuth automatically creates and manages access tokens for tools that support unified authentication. See [Authorize user access to Azure Databricks with OAuth](<oauth_u2m/_index.md>).
- **Service principal authorization:** OAuth requires client credentials (client ID and secret) that Azure Databricks provides after you assign the service principal to workspaces. See [Authorize service principal access to Azure Databricks with OAuth](<oauth_m2m/_index.md>).

To use OAuth access tokens, your Azure Databricks workspace or account administrator must grant your user account or service principal the `CAN USE` permission for the account and workspace features that your code will access.

### Environment variables

To configure unified authentication, set the following environment variables. Some variables apply to both user and service principal authorization, while others are required only for service principals.

| Environment variable | Description |
| --- | --- |
| `DATABRICKS_HOST` | The URL of either your Azure Databricks account console (`https://accounts.azuredatabricks.net`) or your Azure Databricks workspace (`https://{workspace-url-prefix}.azuredatabricks.net`). Choose based on the type of operations your code performs. |
| `DATABRICKS_ACCOUNT_ID` | Used for Azure Databricks account operations. This is your Azure Databricks account ID. To get it, see [Locate your account ID](<../25_Administration/account_settings.md#locate-your-account-id>). |
| `DATABRICKS_CLIENT_ID` | (Service principal OAuth only) The client ID you were assigned when [creating your service principal](<oauth_m2m/_index.md>). |
| `DATABRICKS_CLIENT_SECRET` | (Service principal OAuth only) The client secret you generated when [creating your service principal](<oauth_m2m/_index.md>). |

Rather than setting environment variables manually, consider defining them in a [Databricks configuration profile](#config-profiles) (`.databrickscfg`) on your client machine.

## Configuration profiles

Azure Databricks configuration profiles contain settings and credentials that Azure Databricks tools and SDKs need to authorize access. These profiles are stored in local client files (typically named `.databrickscfg`) for your tools, SDKs, scripts, and apps to use.

For more information, see [Azure Databricks configuration profiles](<config_profiles.md>).

## Third-party integrations

When integrating with third-party services and tools, you must use the authentication mechanisms provided by those services. However, Azure Databricks provides support for common integrations:

- **Databricks Terraform Provider:** Access Azure Databricks APIs from Terraform using your Azure Databricks user account. See [Provision a service principal by using Terraform](<service_principals_1f882c/_index.md>).
- **Git providers:** GitHub, GitLab, and Bitbucket can access Azure Databricks APIs using a Databricks service principal. See [Service principals for CI/CD](<service_principals/_index.md>).
- **Jenkins:** Access Azure Databricks APIs using a Databricks service principal. See [CI/CD with Jenkins on Azure Databricks](<jenkins/_index.md>).

- **Azure DevOps:** Access Azure Databricks APIs using an MS Entra ID-based service principal. See [Authenticate with Azure DevOps on Azure Databricks](<auth_with_azure_devops.md>).
