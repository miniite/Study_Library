---
id: "TOOLS/Databricks/MS_Learn/23_Developers/automate_uc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/automate-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate Unity Catalog setup using Terraform

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/automate-uc)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to automate Unity Catalog setup using Terraform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/automate-uc](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/automate-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can automate Unity Catalog setup by using the [Databricks Terraform provider](<terraform/_index.md>). This article provides links to the Terraform provider Unity Catalog deployment guide and resource reference documentation, along with requirements and validation and deployment tips.

## Requirements

To automate Unity Catalog setup using Terraform, you must have the following:

- Your Azure Databricks account must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- In your Azure tenant, you must have permission to create:
  - A storage account to use with Azure Data Lake Storage. See [Create a storage account to use with Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/create-data-lake-storage-account).
  - A new resource to hold a system-assigned managed identity. This requires that you be a `Contributor` or `Owner` of a resource group in any subscription in the tenant.

To use the Databricks Terraform provider to configure a metastore for Unity Catalog, storage for the metastore, any external storage, and all of their related access credentials, you must have the following:

- An Azure account.
- An account-level admin user in your Azure account.
- On your local development machine, you must have:
  - The Terraform CLI. See [Download Terraform](https://www.terraform.io/downloads.html) on the Terraform website.
  - The Azure CLI, signed in through the `az login` command with a user that has `Contributor` or `Owner` rights to your subscription. See [How to install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). To sign in with a user account or service principal, see [Sign in with the Azure CLI](<azure_cli_login.md>).

    Note

    When you authenticate with automated tools, systems, scripts, and apps, it is a security best practice to sign in through the `az login` command with a Microsoft Entra ID service principal. See [Sign in with a service principal](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli#sign-in-with-a-service-principal) and [Authenticating with Azure Service Principal](https://registry.terraform.io/providers/databricks/databricks/latest/docs#authenticating-with-azure-service-principal).

To use the Databricks Terraform provider to configure all other Unity Catalog infrastructure components, you must have the following:

- An Azure Databricks workspace.
- On your local development machine, you must have:
  - The Terraform CLI. See [Download Terraform](https://www.terraform.io/downloads.html) on the Terraform website.
  - One of the following:
    - Databricks CLI version 0.205 or above, configured with your Azure Databricks [personal access token](<pat/_index.md>) by running `databricks configure --host <workspace-url> --profile <some-unique-profile-name>`. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) and [Personal access token authentication (legacy)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#token-auth).

      Note

      As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).
    - The Azure CLI, signed in through the `az login` command. See [How to install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). To sign in with a user account or service principal, see [Sign in with the Azure CLI](<azure_cli_login.md>).

      Note

      When you authenticate with automated tools, systems, scripts, and apps, it is a security best practice to sign in through the `az login` command with a Microsoft Entra ID service principal. See [Sign in with a service principal](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli#sign-in-with-a-service-principal) and [Authenticating with Azure Service Principal](https://registry.terraform.io/providers/databricks/databricks/latest/docs#authenticating-with-azure-service-principal).
    - The following two Azure Databricks environment variables:

      - `DATABRICKS_HOST`, set to the value of your [workspace instance URL](<../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://dbc-1234567890123456.cloud.databricks.com`
      - `DATABRICKS_TOKEN`, set to the value of your Azure Databricks [personal access token](<pat/_index.md>) or [Microsoft Entra ID (formerly Azure Active Directory) token](<auth.md>). See also [Monitor and revoke personal access tokens](<../26_Security_compliance/tokens/_index.md>).

      To set these environment variables, see your operating system's documentation.

      Note

      As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Terraform provider Unity Catalog deployment guide and resource reference documentation

To learn how to deploy all prerequisites and enable Unity Catalog for a workspace, see [Deploying pre-requisite resources and enabling Unity Catalog](https://registry.terraform.io/providers/databricks/databricks/latest/docs/guides/unity-catalog-azure) in the Databricks Terraform provider documentation.

If you already have some Unity Catalog infrastructure components in place, you can use Terraform to deploy additional Unity Catalog infrastructure components as needed. See each section of the guide referenced in the previous paragraph and the [Unity Catalog section of the Databricks Terraform provider documentation](https://registry.terraform.io/providers/databricks/databricks/latest/docs).

## Validate, plan, deploy, or destroy the resources

- To validate the syntax of the Terraform configurations without deploying them, run the `terraform validate` command.
- To show the actions that Terraform would take to deploy the configurations, run the `terraform plan` command. This command does not actually deploy the configurations.
- To deploy the configurations, run the `terraform deploy` command.
- To delete the deployed resources, run the `terraform destroy` command.
