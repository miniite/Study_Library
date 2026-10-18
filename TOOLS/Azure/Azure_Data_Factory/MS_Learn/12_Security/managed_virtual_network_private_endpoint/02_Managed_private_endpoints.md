---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/managed_virtual_network_private_endpoint/02_Managed_private_endpoints"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory managed virtual network - Managed private endpoints

[← Managed virtual network](<01_Managed_virtual_network.md>) · [Interactive authoring →](<03_Interactive_authoring.md>) · section 2/7 of [Azure Data Factory managed virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about managed virtual network and managed private endpoints in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed private endpoints are private endpoints you create in the Data Factory managed virtual network that establish a private link to Azure resources. Data Factory manages these private endpoints for you.

Data Factory supports private links. You can use Azure Private Link to access Azure platform as a service (PaaS) services like Azure Storage, Azure Cosmos DB, and Azure Synapse Analytics.

When you use a private link, traffic between your data stores and managed virtual network traverses entirely over the Microsoft backbone network. Private link protects against data exfiltration risks. You establish a private link to a resource by creating a private endpoint.

A private endpoint uses a private IP address in the managed virtual network to bring the service into it. Private endpoints are mapped to a specific resource in Azure and not the entire service. You can limit connectivity to a specific resource that your organization approves. For more information, see [Private links and private endpoints](https://learn.microsoft.com/en-us/azure/data-factory/../private-link/index.yml).

> **Note**
> The resource provider Microsoft.Network must be registered to your subscription.

1. Make sure you enable managed virtual network in your data factory.
1. Create a new managed private endpoint in **Manage hub**.

    ![Screenshot that shows new managed private endpoints.](<../../_media/new_managed_private_endpoint_94eee8.png>)

1. When you create a managed private endpoint in Data Factory, you create a private endpoint connection in a **Pending** state. This state initiates an approval workflow. The private link resource owner is responsible for approving or rejecting the connection.

    ![Screenshot that shows the option Manage approvals in Azure portal.](<../../_media/manage_private_endpoint_925949.png>)

1. If the owner approves the connection, the private link is established. Otherwise, the private link isn't established. In either case, the managed private endpoint is updated with the status of the connection.

    ![Screenshot that shows approving a managed private endpoint.](<../../_media/approve_private_endpoint_d40bc5.png>)

Only a managed private endpoint in an approved state can send traffic to a specific private link resource.

> **Note**
> Custom DNS isn't supported in managed virtual network.

> **Note**
> Both managed virtual network and managed private endpoint are under Microsoft subscription.
