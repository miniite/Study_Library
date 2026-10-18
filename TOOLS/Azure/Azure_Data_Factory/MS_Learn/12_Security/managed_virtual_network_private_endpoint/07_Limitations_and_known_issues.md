---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/managed_virtual_network_private_endpoint/07_Limitations_and_known_issues"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory managed virtual network - Limitations and known issues

[← Outbound connection](<06_Outbound_connection.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure Data Factory managed virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about managed virtual network and managed private endpoints in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Linked service creation for Key Vault

When you create a linked service for Key Vault, there's no integration runtime reference. So, you can't create private endpoints during linked service creation of Key Vault. But when you create linked service for data stores that references Key Vault, and this linked service references an integration runtime with managed virtual network enabled, you can create a private endpoint for Key Vault during creation.

- **Test connection:** This operation for a linked service of Key Vault only validates the URL format but doesn't do any network operation.
- **Using private endpoint:** This column is always shown as blank even if you create a private endpoint for Key Vault.

### Linked service creation of Azure HDInsight

The column **Using private endpoint** is always shown as blank even if you create a private endpoint for HDInsight by using a private link service and a load balancer with port forwarding.

![Screenshot that shows a private endpoint for Key Vault.](<../../_media/akv_pe_7a9d86.png>)

### Fully qualified domain name (FQDN) of Azure HDInsight

If you created a custom private link service, the FQDN should end with **azurehdinsight.net**  without leading *privatelink* in domain name when you create a private endpoint. If you use privatelink in domain name, make sure it's valid and you're able to resolve it.  

### Access constraints in managed virtual network with private endpoints
You're unable to access each PaaS resource when both sides are exposed to private link and a private endpoint. This issue is a known limitation of private link and private endpoints.

For example, you have a managed private endpoint for storage account A. You can also access storage account B through public network in the same managed virtual network. But when storage account B has a private endpoint connection from other managed virtual network or customer virtual network, then you can't access storage account B in your managed virtual network through public network.

## Related content

See the following tutorials:

- [Build a copy pipeline using managed virtual network and private endpoints](<../../03_Tutorials/tutorial_copy_data_portal_private/_index.md>)
- [Build mapping dataflow pipeline using managed virtual network and private endpoints](<../../03_Tutorials/tutorial_data_flow_private/_index.md>)
