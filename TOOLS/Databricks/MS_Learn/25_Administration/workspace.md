---
id: "TOOLS/Databricks/MS_Learn/25_Administration/workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a workspace

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/)

<!-- explainer:start -->
> **From Microsoft Learn** - Explore options for creating and managing Azure Databricks workspaces: deployment methods, serverless vs classic, updates, and troubleshooting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Explore your options for creating and managing Azure Databricks workspaces, from first deployment to ongoing management.

## What is a workspace?

A workspace is a Azure Databricks deployment in a cloud service account. It provides a unified environment for working with Azure Databricks assets for a specified set of users.

There are two types of Databricks workspaces available:

- **Serverless workspaces**: A workspace deployment in your Azure Databricks account that comes pre-configured with serverless compute and default storage to provide a completely serverless experience. You can still connect to your cloud storage from serverless workspaces.

- **Hybrid workspaces**: Also referred to as a **Classic** workspace, this workspace deployment provisions storage and compute resources in your existing Azure account. Serverless compute is still available in hybrid workspaces.

## Requirements

Before you create an Azure Databricks workspace, you must have an [Azure subscription](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) that isn't a **Free Trial Subscription**.

If you have a free account, complete the following steps:

1. Go to your profile and change your subscription to **pay-as-you-go**. See [Azure free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
2. [Remove the spending limit](https://learn.microsoft.com/en-us/azure/billing/billing-spending-limit#why-you-might-want-to-remove-the-spending-limit).
3. [Request a quota increase](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/resource-manager-core-quotas-request) for vCPUs in your region.

### Required Azure permissions

To create a Azure Databricks workspace, you must be the one of the following:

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

## Choosing a workspace type

The following sections describe which workspace type is best for common use cases. Use these recommendations to help you decide whether to deploy a serverless or a classic workspace.

### When to choose serverless workspaces

Serverless workspaces are the best choice for most use cases and the easiest way to get started with operational and consumer use cases, such as Lakebase, Genie One, and Databricks Apps.

Serverless workspaces are the best choice for the following use cases:

- Enabling business users to access [Genie One](<../11_Genie/genie_one/_index.md>)
- Creating AI/BI dashboards
- Creating Databricks Apps
- Performing exploratory analytics using notebooks or SQL warehouses
- Connecting to SaaS providers through Lakehouse Federation (but not Lakeflow Connect)
- Using Genie Agents for business use cases
- Creating serverless Lakeflow pipelines

- Using AI features such as AI Search, model serving, AI functions, [Knowledge Assistant](<../13_Develop_agents/knowledge_assistant/_index.md>), or [Supervisor Agent](<../13_Develop_agents/multi_agent_supervisor/_index.md>)

### When to choose classic workspaces

Classic workspaces are the best choice for the following use cases:

- Porting existing legacy Spark code that uses Spark RDDs
- Using Scala or R as your primary coding language
- Streaming data that requires time-based trigger intervals
- Connecting to on-premises systems or private databases directly, through Lakeflow Connect

## Workspace creation options

There are multiple ways to deploy an Azure Databricks workspace. The standard deployment method is through the Azure Portal or Terraform.

- [Deploy a workspace using the Azure Portal](<create_workspace.md>)
- [Deploy a workspace using Terraform](<../23_Developers/azure_workspace.md>)

Additionally, you can create workspaces using the following tools:

- [Deploy a workspace with the Azure CLI](<azure_cli.md>)
- [Deploy a workspace with PowerShell](<powershell.md>)
- [Deploy a workspace with an ARM template](<arm_template.md>)
- [Deploy a workspace with Bicep](<bicep.md>)
