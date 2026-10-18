---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/firewall_support/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable firewall support for your workspace storage account - Requirements

[← What is firewall support for your workspace storage account?](<01_What_is_firewall_support_for_your.md>) · [Connect services outside Azure Databricks to the storage account →](<03_Connect_services_outside_Azure_Dat.md>) · section 2/6 of [Enable firewall support for your workspace storage account](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to enable firewall support for your Azure workspace storage account to limit access to authorized resources and networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your workspace must enable [VNet injection](<../vnet_inject/_index.md>) for connections from the classic compute plane.
- Your workspace must enable [secure cluster connectivity (No Public IP / NPIP)](<../secure_cluster_connectivity/_index.md>) for connections from the classic compute plane.
- Your workspace must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- You must have a separate subnet for the private endpoints for the storage account. This is in addition to the main two subnets for basic Azure Databricks functionality.

  The subnet must be in the same VNet as the workspace or in a separate VNet that the workspace can access. Use the minimum size `/28` in CIDR notation.
- If you are using Cloud Fetch with the Microsoft Fabric Power BI service, you must always use a VNet gateway or on-premises gateway for private access to the workspace storage account. See [Configure private endpoints for Cloud Fetch client VNets (recommended)](#create-private-endpoints-cloud-fetch).
- For Azure CLI or PowerShell deployment methods, you must create a Azure Databricks access connector and save its resource ID before you enable the default workspace storage firewall. This requires using either a system-assigned or user-assigned managed identity. See [Access Connector for Databricks](https://azuremarketplace.microsoft.com/en-au/marketplace/apps/Microsoft.AccessConnector?tab=Overview). You can't use the Azure Databricks access connector in the managed resource group.
