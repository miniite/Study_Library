---
id: "TOOLS/Databricks/MS_Learn/23_Developers/service_principals/01_Requirements_Set_up_GitHub_Actions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service principals for CI/CD - Requirements + Set up GitHub Actions

[← overview](<_index.md>) · [Set up Azure Pipelines →](<02_Set_up_Azure_Pipelines.md>) · section 1/3 of [Service principals for CI/CD](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use service principals with CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- The Azure Databricks OAuth token or Microsoft Entra ID token for an Azure Databricks managed service principal or a Microsoft Entra ID managed service principal. To create an Azure Databricks managed service principal or Microsoft Entra ID managed service principal and its Azure Databricks OAuth token or Microsoft Entra ID token, see [Service principals](<../../25_Administration/service_principals.md>).
- An account with your Git provider.

[GitHub Actions](https://docs.github.com/en/actions) must be able to access your Azure Databricks workspace. If you want to use Azure Databricks [Git folders](<../repos.md>), your workspace must also be able to access GitHub.

To enable GitHub Actions to access your Azure Databricks workspace, you must provide information about your Azure Databricks managed service principal or Microsoft Entra ID managed service principal to GitHub Actions. This can include information such as the **Application (client) ID**, the **Directory (tenant) ID** for a Microsoft Entra ID managed service principal, the Azure Databricks managed service principal's or Microsoft Entra ID managed service principal's client secret, or the `access_token` value for an Azure Databricks managed service principal, depending on the GitHub Action's requirements. For more information, see [Service principals](<../../25_Administration/service_principals.md>) and the GitHub Action's documentation.

If you also want to enable your Azure Databricks workspace to access GitHub when you use Azure Databricks [Git folders](<../repos.md>), you must add the GitHub personal access token for a GitHub machine user to your workspace.

### Provide information about your service principal to GitHub Actions

This section describes how to enable GitHub Actions to access your Azure Databricks workspace.

As a security best practice, Databricks recommends that you do not enter information about your service principal directly into the body of a GitHub Actions file. You should provide this information to GitHub Actions by using GitHub [encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets) instead.

GitHub Actions, such as the ones that Databricks lists in [GitHub Actions](<../github/_index.md>), rely on various GitHub encrypted secrets such as:

- `DATABRICKS_HOST`, which is the value `https://` followed by your [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`.
- `AZURE_CREDENTIALS`, which is a JSON document that represents the output of running the Azure CLI to get information about a Microsoft Entra ID managed service principal. For more information, see the documentation for the GitHub Action.
- `AZURE_SP_APPLICATION_ID`, which is the value of the **Application (client) ID** for a Microsoft Entra ID managed service principal.
- `AZURE_SP_TENANT_ID`, which is the value of the **Directory (tenant) ID** for a Microsoft Entra ID managed service principal.
- `AZURE_SP_CLIENT_SECRET`, which is the value of the client secret's **Value** for a Microsoft Entra ID managed service principal.

For more information about which GitHub encrypted secrets are required for a GitHub Action, see [Service principals](<../../25_Administration/service_principals.md>) and the documentation for that GitHub Action.

To add these GitHub encrypted secrets to your GitHub repository, see [Creating encrypted secrets for a repository](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) in the GitHub documentation. For other approaches to add these GitHub repository secrets, see [Encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets) in the GitHub documentation.

### Add the GitHub personal access token for a GitHub machine user to your Azure Databricks workspace

This section describes how to enable your Azure Databricks workspace to access GitHub with Azure Databricks [Git folders](<../repos.md>). This is an optional task in CI/CD scenarios.

As a security best practice, Databricks recommends that you use GitHub machine users instead of GitHub personal accounts, for many of the same reasons that you should use a service principal instead of an Azure Databricks user. To add the GitHub personal access token for a GitHub machine user to your Azure Databricks workspace, do the following:

1. Create a GitHub machine user, if you do not already have one available. A GitHub *machine user* is a GitHub personal account, separate from your own GitHub personal account, that you can use to automate activity on GitHub. [Create a new separate GitHub account](https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account) to use as a GitHub machine user, if you do not already have one available.

   Note

   When you create a new separate GitHub account as a GitHub machine user, you cannot associate it with the email address for your own GitHub personal account. Instead, see your organization's email administrator about getting a separate email address that you can associate with this new separate GitHub account as a GitHub machine user.

   See your organization's account administrator about managing the separate email address and its associated GitHub machine user and its GitHub personal access tokens within your organization.
2. Give the GitHub machine user access to your GitHub repository. See [Inviting a team or person](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/managing-teams-and-people-with-access-to-your-repository#inviting-a-team-or-person) in the GitHub documentation. To accept the invitation, you may first need to sign out of your GitHub personal account, and then sign back in as the GitHub machine user.
3. Sign in to GitHub as the machine user, and then create a GitHub personal access token for that machine user. See [Create a personal access token](https://docs.github.com/en/enterprise-server@3.4/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) in the GitHub documentation. Be sure to give the GitHub personal access token **repo** access.
4. Gather the Microsoft Entra ID token for your service principal, your GitHub machine username, and then see [Use a service principal with Databricks Git folders](<../automate_with_sp.md>).
