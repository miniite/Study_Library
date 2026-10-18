---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/firewall_support/06_Enable_storage_firewall_support_us"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable firewall support for your workspace storage account - Enable storage firewall support using PowerShell

[← Enable storage firewall support using the Azure CLI](<05_Enable_storage_firewall_support_us.md>) · [overview ↑](<_index.md>) · section 6/6 of [Enable firewall support for your workspace storage account](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to enable firewall support for your Azure workspace storage account to limit access to authorized resources and networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- To enable firewall support using the access connector with a system-assigned identity, in Cloud Shell run:

  ```powershell
  Update-AzDatabricksWorkspace `
     -Name "<workspace-name>" `
     -ResourceGroupName "<resource-group-name>" `
     -SubscriptionId "<subscription-ID>" `
     -Sku "Premium" `
     -AccessConnectorId "/subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.Databricks/accessConnectors/<access-connector-name>" `
     -AccessConnectorIdentityType "SystemAssigned" `
     -DefaultStorageFirewall "Enabled"
  ```
- To enable firewall support using the access connector with a user-assigned identity, in Cloud Shell run:

  ```powershell
  Update-AzDatabricksWorkspace `
     -Name "<workspace-name>" `
     -ResourceGroupName "<resource-group-name>" `
     -SubscriptionId "<subscription-ID>" `
     -Sku "Premium" `
     -AccessConnectorId "/subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.Databricks/accessConnectors/<access-connector-name>" `
     -AccessConnectorIdentityType "UserAssigned" `
     -AccessConnectorUserAssignedIdentityId "/subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.ManagedIdentity/userAssignedIdentities/<managed-identity-name>" `
     -DefaultStorageFirewall "Enabled"
  ```
- To disable firewall support using the access connector, in Cloud Shell run:

  ```powershell
  Update-AzDatabricksWorkspace `
     -Name "<workspace-name>" `
     -ResourceGroupName "<resource-group-name>" `
     -SubscriptionId "<subscription-ID>" `
     -DefaultStorageFirewall "Disabled"
  ```
