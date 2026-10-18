---
id: "TOOLS/Databricks/MS_Learn/25_Administration/create_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/create-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a workspace using the Azure Portal

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/create-workspace)

<!-- explainer:start -->
> **From Microsoft Learn** - Create Azure Databricks workspaces, check deployment status, and recover from a failed deployment by fixing the configuration and creating a new one.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/create-workspace](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/create-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to deploy a workspace using the Azure Portal. These instructions can be used to deploy a serverless workspace (Public Preview) or a classic workspace.

Important

In a future release, Azure Databricks plans to deprecate classic workspace creation with a Azure Databricks-managed VNet. For new workspaces, Azure Databricks recommends a [serverless workspace](<serverless_workspaces.md>) for the simplest quick start, or [VNet injection](<../26_Security_compliance/vnet_inject/_index.md>) if you require a classic workspace. For details, see [Classic workspace creation with a Azure Databricks-managed VNet will soon be deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#azure-managed-vnet-deprecation).

## Video walkthrough

This video demonstrates how to deploy a workspace using the Azure Portal (4 minutes).

## Use the portal to create an Azure Databricks workspace

1. Sign in to the [Azure portal](https://portal.azure.com).
2. In the Azure portal, select **Create a resource** > **Analytics** > **Azure Databricks**.
3. Under **Azure Databricks Service**, provide the values to create a Databricks workspace.

   | Property | Description |
   | --- | --- |
   | **Workspace name** | Provide a name for your Databricks workspace |
   | **Subscription** | From the drop-down menu, select your Azure subscription. |
   | **Resource group** | Specify whether you want to create a new resource group or use an existing one. A resource group is a container that holds related resources for an Azure solution. For more information, see [Azure Resource Group overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview). |
   | **Location** | Select an available region. For available regions, see [Azure services available by region](https://azure.microsoft.com/regions/services/). |
   | **Pricing Tier** | Choose between **Standard**, **Premium**, or **Trial**. For more information on these tiers, see [Databricks pricing page](https://azure.microsoft.com/pricing/details/databricks/). |
   | **Workspace type** | Choose between **Serverless**, which creates a serverless workspace and **Hybrid**, which creates a classic workspace. |
4. If you would like to set up [customer-managed keys](<../26_Security_compliance/customer_managed_key_managed_services_azure/_index.md>), click **Next: Encryption** and set up a key for managed services.
5. Select **Review + Create**, and then **Create**. Workspace creation usually takes a few minutes, but can take up to several hours to complete. During workspace creation, you can view the deployment status in **Notifications**. After this process is finished, your user account is automatically added as an admin user in the workspace.

Note

When a workspace deployment fails, the workspace is still created in a failed state. Delete the failed workspace and create a new workspace that resolves the deployment errors. When you delete the failed workspace, the managed resource group and any successfully deployed resources are also deleted.

## View workspace status

After you create a workspace, you can view its status on the **Workspaces** page.

- **Provisioning**: In progress. Provisioning usually takes a few minutes, but can take up to several hours on some occasions. Refresh the page to see the latest status.

- **Running**: Successful workspace deployment.
- **Failed**: Failed deployment.
- **Banned**: Contact your Azure Databricks account team.
- **Cancelling**: In the process of cancellation.

## Log in to the workspace

1. Go to the [account console](https://accounts.azuredatabricks.net) and click the **Workspaces** icon.
2. On the row with your workspace, click **Open**.

## Next steps

Now that you have deployed a workspace, you can start building out your data strategy. Databricks recommends the following articles:

- Add users, groups, and service principals to your workspace. [Manage users, service principals, and groups](<users_groups/_index.md>).
- Learn about data governance and privileges in Azure Databricks. See [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).
- Connect your Databricks workspace to your external data sources. See [Connect to data sources and external services](<../06_Data_guides/connect.md>).
- Ingest your data into the workspace. See [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).
- Learn about managing access to workspace objects like notebooks, compute, dashboards, queries. See [Access control lists](<../26_Security_compliance/access_control/_index.md>).
