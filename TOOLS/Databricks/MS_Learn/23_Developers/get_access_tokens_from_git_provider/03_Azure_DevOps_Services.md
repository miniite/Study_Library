---
id: "TOOLS/Databricks/MS_Learn/23_Developers/get_access_tokens_from_git_provider/03_Azure_DevOps_Services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Git provider to Databricks - Azure DevOps Services

[← GitLab](<02_GitLab.md>) · [Bitbucket →](<04_Bitbucket.md>) · section 3/4 of [Connect your Git provider to Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to configure Git credentials and connect Azure Databricks to a Git provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider](https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Microsoft Entra ID

If you authenticate using Microsoft Entra ID, [Azure DevOps Services](https://learn.microsoft.com/en-us/azure/devops/?view=vsts) authentication happens automatically. Your Azure DevOps Services organization must be linked to the same Microsoft Entra ID tenant as Azure Databricks. The Microsoft Entra ID service endpoint must be accessible from both the private and public subnets of the Azure Databricks workspace. For more information, see [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../../26_Security_compliance/vnet_inject/_index.md>).

To set your Git provider in Azure Databricks:

1. Click your username in the upper-right corner of any page, then select **Settings**.
2. Click the **Linked accounts** tab.
3. Set your provider to **Azure DevOps Services**.

   ![Azure DevOps Services GitHub provider](<../../_media/devops_provider_credentials_c152c1_72baef.png>)

### Personal access token

Use a personal access token when your Azure Databricks and Azure DevOps repositories aren't in the same Microsoft Entra ID tenancy.

The Microsoft Entra ID service endpoint must be accessible from both the private and public subnets of the Azure Databricks workspace. For more information, see [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../../26_Security_compliance/vnet_inject/_index.md>).

To create a personal access token in Azure DevOps:

1. Go to dev.azure.com and sign in to the DevOps organization containing your repository.
2. Click the user settings icon and select **Personal Access Tokens**.
3. Click **+ New Token**.
4. Configure the token:
   - Enter a name for the token.
   - Select the organization (repository name).
   - Set an expiration date.
   - Choose the required scope, such as **Full access**.
5. Copy the access token.
6. In Azure Databricks, go to **Settings** > **Linked accounts** and enter the token.
7. In **Git provider username or email**, enter the email address you use to sign in to the DevOps organization.
