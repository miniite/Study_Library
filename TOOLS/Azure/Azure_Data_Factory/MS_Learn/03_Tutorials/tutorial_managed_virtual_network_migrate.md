---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_migrate"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-migrate"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to move existing Azure integration runtime to an Azure integration runtime in a managed virtual network

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-migrate)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial provides steps to move existing Azure integration runtime to an Azure integration runtime in a managed virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-migrate](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Managed virtual network provides a secure and manageable data integration solution. With managed virtual network, you can create the Azure integration runtime as part of a managed virtual network and use private endpoints to securely connect to supported data stores. Data traffic goes through Azure private links that provide secured connectivity to the data source. In addition, it prevents data exfiltration to the public internet. 
This tutorial provides steps to move existing Azure integration runtime to an Azure integration runtime in a managed virtual network.

## Azure Data Factory
For Azure Data Factory, you can move existing Azure integration runtime directly by following steps:
1. Enable managed virtual network on your Azure integration runtime. You can enable it either on a new Azure integration time or an existing one.

![Screenshot of enabling managed virtual network during the creation or edit Azure integration runtime.](<../_media/enable_managed_virtual_network_15794d.png>)

> **Note**
> You can't enable managed virtual network on the default auto-resolve integration runtime.

2. Modify all the integration runtime references in the linked service to the newly created Azure integration runtime in the managed virtual network. 

![Screenshot of modifying the integration runtime reference in the linked service.](<../_media/modify_linked_service_15e7b1.png>)

## Azure Synapse Analytics
For Azure Synapse Analytics, Azure integration runtime can't be moved directly in existing workspace. You need to create a new workspace with a managed workspace virtual network. In new workspace, Azure integration runtime is in a managed virtual network and you can reference it in the linked service.

## Related content

Advance to the following tutorial to learn about managed virtual network:

> [!div class="nextstepaction"]
> [Managed virtual network](<../12_Security/managed_virtual_network_private_endpoint/_index.md>)
