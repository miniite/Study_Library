---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate access to Azure Databricks using OAuth token federation

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about OAuth token federation authentication and authorization for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides overview information about OAuth token federation for accessing Azure Databricks account and workspace resources using tokens from your identity provider.

## What is Databricks OAuth token federation?

Databricks OAuth token federation enables you to securely access Databricks APIs using tokens from your trusted identity providers (IdPs). OAuth token federation eliminates the need to manage and rotate Databricks secrets such as personal access tokens and Databricks OAuth client secrets.

Using Databricks OAuth token federation, users and service principals exchange JWT (JSON Web Tokens) tokens from your identity provider for Databricks OAuth tokens, which can then be used to access Databricks APIs.

## Why is OAuth token federation strongly recommended for workloads?

OAuth token federation is a simpler and more secure method for authenticating to Databricks, especially for automated workloads. Your workload authenticates to Databricks as a service principal in your Databricks account, using workload identity tokens issued by the automation environment. The Databricks SDKs and Databricks CLI automatically fetch these workload identity tokens and exchange them for Databricks OAuth tokens, which eliminates the need manage and rotate Databricks secrets.

## What types of token federation are supported?

Databricks supports two types of token federation:

- **Account-wide token federation** enables all users and service principals in your Databricks account to access Databricks APIs using tokens from your identity provider. Account-wide token federation allows you to centralize the management of token issuance policies in your identity provider, and is typically used in combination with SCIM, so users in your identity provider are synchronized into your Azure Databricks account. See [Account-wide token federation](<oauth_federation_policy/_index.md>).
- **Workload identity federation** allows your automated workloads running outside of Azure Databricks to access Databricks APIs without the need for Databricks secrets. With workload identity federation, your application (workload) authenticates to Databricks as a Databricks service principal using tokens issued by the workload runtime. See [Workload identity federation](<oauth_federation_policy/_index.md>).

Note

Microsoft Azure users can also use MS Entra tokens to securely use the Databricks CLI and APIs.

## How do I configure OAuth token federation?

To configure OAuth token federation for your Databricks account or workload:

1. Determine whether you will use account-wide token federation or workload identity federation.
2. Create a [federation policy](<oauth_federation_policy/_index.md>). You will need:

   - Your [account ID](<../25_Administration/account_settings.md#locate-your-account-id>) (for account-wide token federation).
   - The ID of the [service principal](<../25_Administration/manage_service_principals/_index.md>) you will use (for workload identity federation).
   - Information from the tool or provider that will issue federated tokens.
3. Configure the tool or identity provider to authenticate to Databricks using federated tokens. For example configuration for common CI/CD identity providers, see [Enable workload identity federation in CI/CD](<oauth_federation_provider.md>).

## Additional resources

- [Databricks unified authentication](<unified_auth.md>)
- [Authorize user access to Azure Databricks with OAuth](<oauth_u2m/_index.md>)
- [Authorize service principal access to Azure Databricks with OAuth](<oauth_m2m/_index.md>)
