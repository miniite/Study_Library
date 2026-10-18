---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_private_site_access/01_Topology_Create_a_virtual_machine"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Establish Azure Functions private site access - Topology + Create a virtual machine

[← overview](<_index.md>) · [Configure Azure Bastion →](<02_Configure_Azure_Bastion.md>) · section 1/6 of [Tutorial: Establish Azure Functions private site access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn to set up Azure virtual network private site access for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Topology

The following diagram shows the architecture of the solution to be created:

![High-level architecture diagram for private site access solution](<../../_media/topology_29ce78.png>)

## Prerequisites

For this tutorial, it's important that you understand IP addressing and subnetting. You can start with [this article that covers the basics of addressing and subnetting](https://support.microsoft.com/help/164015/understanding-tcp-ip-addressing-and-subnetting-basics). Many more articles and videos are available online.

## Sign in to Azure portal

Sign in to the [Azure portal](https://portal.azure.com).

The first step in this tutorial is to create a new virtual machine inside a virtual network.  The virtual machine will be used to access your function once you've restricted its access to only be available from within the virtual network.

1. Select the **Create a resource** button.

1. In the search field, type **Windows Server**, and select **Windows Server** in the search results.

1. Select **Windows Server 2019 Datacenter** from the list of Windows Server options, and press the **Create** button.

1. In the _Basics_ tab, use the VM settings as specified in the table below the image:

    >[!div class="mx-imgBorder"]
    >![Basics tab for a new Windows VM](<../../_media/create_vm_3_424d0a.png>)

    | Setting      | Suggested value  | Description      |
    | ------------ | ---------------- | ---------------- |
    | _Subscription_ | Your subscription | The subscription under which your resources are created. |
    | [_Resource group_](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview) | myResourceGroup | Choose the resource group to contain all the resources for this tutorial.  Using the same resource group makes it easier to clean up resources when you're done with this tutorial. |
    | _Virtual machine name_ | myVM | The VM name needs to be unique in the resource group |
    | [_Region_](https://azure.microsoft.com/regions/) | (US) North Central US | Choose a region near you or near the functions to be accessed. |
    | _Public inbound ports_ | None | Select **None** to ensure there is no inbound connectivity to the VM from the internet. Remote access to the VM will be configured via the Azure Bastion service. |

1. Choose the _Networking_ tab and select **Create new** to configure a new virtual network.

    >[!div class="mx-imgBorder"]
    >![Screenshot that shows the "Networking" tab with the "Create new" action highlighted in the "Virtual network" section.](<../../_media/create_vm_networking_a1cb8b.png>)

1. In _Create virtual network_, use the settings in the table below the image:

    >[!div class="mx-imgBorder"]
    >![Create a new virtual network for the new VM](<../../_media/create_vm_vnet_1_99dc77.png>)

    | Setting      | Suggested value  | Description      |
    | ------------ | ---------------- | ---------------- |
    | _Name_ | myResourceGroup-vnet | You can use the default name generated for your virtual network. |
    | _Address range_ | 10.10.0.0/16 | Use a single address range for the virtual network. |
    | _Subnet name_ | Tutorial | Name of the subnet. |
    | _Address range_ (subnet) | 10.10.1.0/24 | The subnet size defines how many interfaces can be added to the subnet. This subnet is used by the VM. A /24 subnet provides 254 host addresses. |

1. Select **OK** to create the virtual network.
1. Back in the _Networking_ tab, ensure **None** is selected for _Public IP_.
1. Choose the _Management_ tab, then in _Diagnostic storage account_, choose **Create new** to create a new Storage account.
1. Leave the default values for the _Identity_, _Auto-shutdown_, and _Backup_ sections.
1. Select _Review + create_. After validation completes, select **Create**. The VM create process takes a few minutes.
