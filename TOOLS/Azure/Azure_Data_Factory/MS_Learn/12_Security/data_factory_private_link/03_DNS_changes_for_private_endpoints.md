---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_factory_private_link/03_DNS_changes_for_private_endpoints"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Private Link for Azure Data Factory - DNS changes for private endpoints

[← Configure private endpoint for communication between self-hosted IR and Data Factory](<02_Configure_private_endpoint_for_com.md>) · [Set up a private endpoint link for Data Factory →](<04_Set_up_a_private_endpoint_link_for.md>) · section 3/4 of [Azure Private Link for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about how Azure Private Link works in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a private endpoint, the DNS CNAME resource record for the data factory is updated to an alias in a subdomain with the prefix *privatelink*. By default, we also create a [private DNS zone](https://learn.microsoft.com/en-us/azure/data-factory/../dns/private-dns-overview), corresponding to the *privatelink* subdomain, with the DNS A resource records for the private endpoints.

When you resolve the data factory endpoint URL from outside the virtual network with the private endpoint, it resolves to the public endpoint of Data Factory. When resolved from the virtual network hosting the private endpoint, the storage endpoint URL resolves to the private endpoint's IP address.

For the preceding illustrated example, the DNS resource records for the data factory called DataFactoryA, when resolved from outside the virtual network hosting the private endpoint, will be:

| Name | Type | Value |
| ---------- | -------- | --------------- |
| DataFactoryA.{region}.datafactory.azure.net |	CNAME	| < Data Factory public endpoint > |
| < Data Factory public endpoint >	| A | < Data Factory public IP address > |

The DNS resource records for DataFactoryA, when resolved in the virtual network hosting the private endpoint, will be:

| Name | Type | Value |
| ---------- | -------- | --------------- |
| DataFactoryA.{region}.datafactory.azure.net | CNAME	| DataFactoryA.{region}.privatelink.datafactory.azure.net |
| DataFactoryA.{region}.privatelink.datafactory.azure.net	| A | < private endpoint IP address > |

If you're using a custom DNS server on your network, clients must be able to resolve the FQDN for the data factory endpoint to the private endpoint IP address. You should configure your DNS server to delegate your Private Link subdomain to the private DNS zone for the virtual network. Or you can configure the A records for DataFactoryA.{region}.datafactory.azure.net with the private endpoint IP address.

- [Name resolution for resources in Azure virtual networks](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances#name-resolution-that-uses-your-own-dns-server)
- [DNS configuration for private endpoints](https://learn.microsoft.com/en-us/azure/data-factory/../private-link/private-endpoint-overview#dns-configuration)

 > **Note**
   > Currently, there's only one Data Factory portal endpoint, so there's only one private endpoint for the portal in a DNS zone. Attempting to create a second or subsequent portal private endpoint overwrites the previously created private DNS entry for portal.
