---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_f20e7b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for Declarative Automation Bundles

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/authentication)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure authentication for Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to configure authentication for Declarative Automation Bundles. See [What are Declarative Automation Bundles?](<bundles_ac2b9f.md>).

You deploy and run Declarative Automation Bundles within the context of two types of authentication scenarios: *attended* and *unattended*:

- Attended authentication scenarios (user-to-machine) are manual workflows, for example, using your web browser on your local machine to log in to your target Azure Databricks workspace when prompted by the Databricks CLI. This method is ideal for experimenting or for rapid development.
- Unattended authentication scenarios (machine-to-machine) are fully automated CI/CD workflows, for example, when using CI/CD systems such as GitHub.

The following sections recommend the Azure Databricks authentication types and settings to use for Declarative Automation Bundles, based on these two types of authentication scenarios.

## Attended authentication

For attended authentication scenarios with Declarative Automation Bundles, Databricks recommends that you use [OAuth user-to-machine (U2M) authentication](#u2m) for your Azure Databricks user account in the target workspace.

You can also use a [personal access token](#pat) associated with your Azure Databricks user account for the target workspace.

For more information about these Azure Databricks authentication types, see [Authorization methods](<auth.md#auth-types>).

For storing authentication settings for attended authentication scenarios, Databricks recommends that you use Azure Databricks configuration profiles on your local development machine. Configuration profiles enable you to quickly switch among different Azure Databricks authentication contexts to do rapid local development among multiple Azure Databricks workspaces. With profiles, you can use the `--profile` or `-p` options to specify a particular profile when running the bundle `validate`, `deploy`, `run`, and `destroy` commands with the Databricks CLI. See [Azure Databricks configuration profiles](<config_profiles.md>).

Note

If it exists, the `DEFAULT` configuration profile is used when the command-line option `-p <profile-name>` or the `profile` (or `host`) mapping is not specified.

Databricks also supports the use of the `profile` mapping within the [workspace](<reference_7081ff/14_workspace.md#workspace>) mapping to specify the profile to use for each target workspace in your bundle configuration files. However, hard-coded mappings make your bundle configuration files less reusable across projects.

## Unattended authentication

For unattended authentication scenarios with Declarative Automation Bundles, Databricks recommends that you use the following Azure Databricks authentication types, in the following order of preference:

- [Azure managed identities authentication](#azure-mi) with an Azure managed identity registered with an Azure virtual machine, if this setup is supported by your CI/CD system.
- [OAuth machine-to-machine (M2M) authentication](#m2m) for a Azure Databricks managed service principal in the target workspace.
- [Microsoft Entra ID service principal authentication](#azure-sp) for a Microsoft Entra ID managed service principal in the target workspace.

For more information about these Azure Databricks authentication types, see [Authorization methods](<auth.md#auth-types>).

For unattended authentication scenarios, Databricks recommends using environment variables to store Azure Databricks authentication settings in your target CI/CD system, because CI/CD systems are typically optimized for this.

For Declarative Automation Bundles projects used in CI/CD systems designed to work with multiple Azure Databricks workspaces (for example, three separate but related development, staging, and production workspaces), Azure Databricks recommends that you use service principals for authentication and that you give one service principal access to all participating workspaces. This enables you to use the same environment variables across all of the project's workspaces.

Databricks also supports the use of hard-coded, authentication-related settings in the [workspace](<reference_7081ff/14_workspace.md#workspace>) mapping for target workspaces in your bundle configuration files. However, hard-coded settings make your bundles configuration less reusable across projects and risk exposing sensitive information such as service principal IDs.

For unattended authentication scenarios, you must also install the Databricks CLI on the associated compute resources, as follows:

- For manual installation, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- For GitHub, see [GitHub Actions](<github/_index.md>).

## Azure managed identities authentication

To set up Azure managed identities authentication, see [Authenticate with Azure managed identities](<azure_mi/_index.md>).

The list of environment variables to set for unattended authentication is in the workspace-level operations coverage in the “Environment” section of [Authenticate with Azure managed identities](<azure_mi/_index.md>). To set environment variables, see the documentation for your operating system or CI/CD system provider.

## OAuth machine-to-machine (M2M) authentication

To set up OAuth M2M authentication, see [Authorize service principal access to Azure Databricks with OAuth](<oauth_m2m/_index.md>).

The list of environment variables to set for unattended authentication is in the workspace-level operations coverage of the “Environment” section of [Authorize service principal access to Azure Databricks with OAuth](<oauth_m2m/_index.md>). To set environment variables, see the documentation for your operating system or CI/CD system provider.

## Microsoft Entra ID service principal authentication

To set up Microsoft Entra ID service principal authentication, see [Authenticate with Microsoft Entra service principals](<azure_sp/_index.md>).

The list of environment variables to set for unattended authentication is in the workspace-level operations coverage in the “Environment” section of [Authenticate with Microsoft Entra service principals](<azure_sp/_index.md>). To set environment variables, see the documentation for your operating system or CI/CD system provider.

## Azure CLI authentication

To set up Azure CLI authentication, see [Authenticate with the Azure CLI](<azure_cli/_index.md>).

For attended authentication scenarios, to create an Azure Databricks configuration profile, see the “Profile” section in [Authenticate with the Azure CLI](<azure_cli/_index.md>).

## OAuth user-to-machine (U2M) authentication

To set up OAuth U2M authentication, see the “CLI” section in [Authorize user access to Azure Databricks with OAuth](<oauth_u2m/_index.md>).

For attended authentication scenarios, completing the instructions in the “CLI” section of [Authorize user access to Azure Databricks with OAuth](<oauth_u2m/_index.md>) automatically creates an Azure Databricks configuration profile for you.

## Azure Databricks personal access token authentication

To create an Azure Databricks personal access token, see [Authenticate with Azure Databricks personal access tokens (legacy)](<pat/_index.md>).

For attended authentication scenarios, to create an Azure Databricks configuration profile, see the “CLI” section in [Authenticate with Azure Databricks personal access tokens (legacy)](<pat/_index.md>).

The list of environment variables to set for unattended authentication is in the workspace-level operations coverage in the “Environment” section of [Authenticate with Azure Databricks personal access tokens (legacy)](<pat/_index.md>). To set environment variables, see the documentation for your operating system or CI/CD system provider.
