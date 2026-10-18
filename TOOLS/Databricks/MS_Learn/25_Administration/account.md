---
id: "TOOLS/Databricks/MS_Learn/25_Administration/account"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/account"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your subscription

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/account)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage your Azure Databricks account subscription. Including deleting the account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/account](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to upgrade, downgrade, or cancel your Azure Databricks subscription.

## Upgrade or downgrade an Azure Databricks Workspace

Note

Azure Databricks has announced the end of life for Standard tier workspaces. Customers have until October 1, 2026, to upgrade existing workspaces to the Premium tier. Any remaining Standard tier workspaces will be automatically upgraded to the Premium tier on October 1, 2026. See [End of life for Standard tier workspaces on Azure Databricks](<standard_tier.md>) for more information.

Azure Databricks is available with two pricing options, Standard and Premium, which offer features for different types of workloads. For information on the differences between the tiers, see [Azure Databricks pricing](https://azure.microsoft.com/pricing/details/databricks/).

You specify an option when you create an Azure Databricks workspace. If you change your mind about the features you want in the workspace, you can change its pricing tier. This section describes how to upgrade an Azure Databricks workspace from Standard to Premium and downgrade from Premium to Standard.

For workspaces in Databricks-managed virtual networks, you can perform an upgrade or downgrade using the Azure portal, an Azure Resource Manager (ARM) template, or the Azure REST API and CLI.

For workspaces in [your own virtual network](<../26_Security_compliance/vnet_inject/_index.md>) (that is, workspaces created using “VNet injection”), you can perform an upgrade or downgrade using the Azure portal or an Azure Resource Manager (ARM) template.

Note

Notebooks, users, and cluster configurations are retained when you upgrade or downgrade a workspace, but active clusters might be terminated.

Access control settings are disabled by default on workspaces that are upgraded from the Standard plan to the Premium plan. Once an access control setting is enabled, it can not be disabled. For more information, see [Access controls lists can be enabled on upgraded workspaces](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2024/january#acls).

### Azure portal

To upgrade your Azure Databricks workspace pricing plan, go to your workspace in the Azure portal then click **Upgrade to Premium**.

If you don't see the upgrade button, you can create a new workspace in the Azure portal with the exact same parameters as your current workspace, only updating the **Pricing Tier**. Make sure the following parameters are exactly the same:

- Subscription
- Resource Group
- Workspace name
- Location

### ARM template

To upgrade using an ARM template, use either the [base template](https://azure.microsoft.com/resources/templates/databricks-workspace/) or [custom CIDR range](https://azure.microsoft.com/resources/templates/databricks-workspace-with-custom-vnet-address/) template, depending on what was used for the Standard workspace. Recreate the workspace with exactly the same parameters:

- Subscription
- Resource Group
- Workspace name
- Location
- CIDR range (only if you use a template that specifies a *custom* CIDR range)

Set the `pricingTier` parameter to Premium.

To downgrade from Premium to Standard, follow the same procedure and set the `pricingTier` to Standard.

### REST API or CLI

Note

You cannot upgrade or downgrade the pricing plan for workspaces created in [your own virtual network](<../26_Security_compliance/vnet_inject/_index.md>) using the Azure Databricks workspace creation API or Azure CLI. You must use the [Azure portal](#azure-portal) or an [ARM template](#arm-template).

To upgrade, use the [Azure Databricks workspace creation API](https://learn.microsoft.com/en-us/rest/api/databricks/workspaces/createorupdate) to recreate the workspace with exactly the same parameters as the Standard workspace, specifying the `sku` property as Premium. To use the API, you must register a client application with Microsoft Entra ID and [get an access token](https://learn.microsoft.com/en-us/rest/api/azure/).

You can also perform the upgrade using the Azure CLI [Resource Update](https://learn.microsoft.com/en-us/cli/azure/resource?view=azure-cli-latest) command. You won't need to register a client application or get an access token separately.

To downgrade from Premium to Standard, follow the same procedure and specify the `sku` property as Standard.

## Cancel an Azure subscription

To cancel your Azure subscription, see [Cancel your subscription for Azure](https://learn.microsoft.com/en-us/azure/billing/billing-how-to-cancel-azure-subscription).
