---
id: "TOOLS/Databricks/MS_Learn/03_Sign_up_for_Databricks/free_trial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/03_Sign_up_for_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-trial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sign up for Azure Databricks for free

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-trial)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up a Databricks free trial.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-trial](https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-trial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to create your Azure Databricks account and start your free trial. With the free trial, you are eligible to receive credit for free Databricks usage, valid for 14 days after you start your trial.

## Create an Azure Databricks workspace

To sign up for the Databricks free trial, you will create a new Azure Databricks workspace using the Azure portal. When you create the workspace, you can select the **Trial (Premium - 14-Days Free DBUs)** pricing tier to give the workspace access to free Premium Azure Databricks DBUs for 14 days.

## Prerequisites

- You must have an [Azure subscription](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) that isn't a **Free Trial Subscription**. If you have a free account, complete the following steps:
  - Go to your profile and change your subscription to **pay-as-you-go**. See [Azure free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
  - [Remove the spending limit](https://learn.microsoft.com/en-us/azure/billing/billing-spending-limit#why-you-might-want-to-remove-the-spending-limit).
  - [Request a quota increase](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/resource-manager-core-quotas-request) for vCPUs in your region.
- Sign in to the [Azure portal](https://portal.azure.com).

## Required Azure permissions

To create a Azure Databricks workspace, you must be one of the following:

- A user with the Azure **Contributor** or **Owner** role at the subscription level.
- A user with a custom role definition that has the following list of permissions:

  - `Microsoft.Databricks/workspaces/*`
  - `Microsoft.Databricks/locations/operationStatuses/read`
  - `Microsoft.Resources/subscriptions/resourceGroups/read`
  - `Microsoft.Resources/subscriptions/resourceGroups/write`
  - `Microsoft.Databricks/accessConnectors/*`
  - `Microsoft.Compute/register/action`
  - `Microsoft.ManagedIdentity/register/action`
  - `Microsoft.Storage/register/action`
  - `Microsoft.Network/register/action`
  - `Microsoft.Resources/deployments/validate/action`
  - `Microsoft.Resources/deployments/write`
  - `Microsoft.Resources/deployments/read`

  Note

  The `Microsoft.Compute/register/action`, `Microsoft.ManagedIdentity/register/action`, `Microsoft.Storage/register/action`, `Microsoft.Network/register/action` permissions are not required if these providers are already registered in the subscription. See [Register resource provider](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types).

## Use the portal to create an Azure Databricks workspace

1. In the Azure portal, select **Create a resource** > **Analytics** > **Azure Databricks**.
2. Under **Azure Databricks Service**, provide the values to create a Databricks workspace.

   | Property | Description |
   | --- | --- |
   | **Workspace name** | Provide a name for your Databricks workspace |
   | **Subscription** | From the drop-down, select your Azure subscription. |
   | **Resource group** | Specify whether you want to create a new resource group or use an existing one. A resource group is a container that holds related resources for an Azure solution. For more information, see [Azure Resource Group overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview). |
   | **Location** | Select **West US 2**. For other available regions, see [Azure services available by region](https://azure.microsoft.com/regions/services/). |
   | **Pricing Tier** | Choose between **Standard**, **Premium**, or **Trial**. For more information on these tiers, see [Databricks pricing page](https://azure.microsoft.com/pricing/details/databricks/). |
3. Select **Review + Create**, and then **Create**. The workspace creation takes a few minutes. During workspace creation, you can view the deployment status in **Notifications**. Once this process is finished, your user account is automatically added as an admin user in the workspace.

Note

When a workspace deployment fails, the workspace is still created in a failed state. Delete the failed workspace and create a new workspace that resolves the deployment errors. When you delete the failed workspace, the managed resource group and any successfully deployed resources are also deleted.

## Next steps

Your next steps depend on whether you want to continue setting up your account organization and security or want to start building out data pipelines:

- Connect your Databricks workspace to external data sources. See [Connect to data sources and external services](<../06_Data_guides/connect.md>).
- Ingest your data into the workspace. See [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).
- Onboard data to your workspace in Databricks SQL. See [Use standalone streaming tables](<../09_Data_warehousing/streaming/_index.md>).
- Learn about managing access to data in your workspace. See [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).
- Learn about managing access to workspace objects like notebooks, compute, dashboards, and queries. See [Access control lists](<../26_Security_compliance/access_control/_index.md>).
