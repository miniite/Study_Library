---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/firewall_support/04_Connections_from_serverless_comput"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable firewall support for your workspace storage account - Connections from serverless compute

[← Connect services outside Azure Databricks to the storage account](<03_Connect_services_outside_Azure_Dat.md>) · [Enable storage firewall support using the Azure CLI →](<05_Enable_storage_firewall_support_us.md>) · section 4/6 of [Enable firewall support for your workspace storage account](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to enable firewall support for your Azure workspace storage account to limit access to authorized resources and networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Azure Databricks is onboarding all existing workspace storage accounts that have enabled firewalls to a network security perimeter that allows the `AzureDatabricksServerless` service tag. This onboarding is expected to complete by the end of 2026.

When you enable firewall support, Azure Databricks automatically onboards the workspace storage account to a network security perimeter that allows the `AzureDatabricksServerless` service tag. This lets Azure Databricks serverless compute connect through service endpoints. To connect through private endpoints, add a private endpoint rule to your NCC for the workspace storage account. See [Configure private connectivity to Azure resources](<../serverless_private_link/_index.md>).

If you want to manage your own network security perimeter, you can detach the Azure Databricks-provisioned network security perimeter and attach your own. The switchover causes a brief pause in service. Prepare your replacement network security perimeter in advance and plan for a maintenance window.

Warning

Enabling firewall support using the Azure CLI or PowerShell automatically deletes the existing Azure Databricks access connector in the managed resource group as part of the network security perimeter (NSP) mapping. This deletion is by design and can't be undone. Unity Catalog external locations that rely on the deleted connector lose access until you remap them to another connector.

Before you proceed, do the following:

1. Note all external locations that are mapped to the access connector in the managed resource group.
2. Create a replacement access connector outside the managed resource group, and grant it the roles that those external locations require. See [Access Connector for Databricks](https://azuremarketplace.microsoft.com/marketplace/apps/Microsoft.AccessConnector?tab=Overview).
3. After firewall support is enabled, remap the affected external locations to the replacement connector.
