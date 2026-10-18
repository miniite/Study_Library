---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_private_site_access/02_Configure_Azure_Bastion"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Establish Azure Functions private site access - Configure Azure Bastion

[← Topology + Create a virtual machine](<01_Topology_Create_a_virtual_machine.md>) · [Create an Azure Functions app →](<03_Create_an_Azure_Functions_app.md>) · section 2/6 of [Tutorial: Establish Azure Functions private site access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn to set up Azure virtual network private site access for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Azure Bastion](https://azure.microsoft.com/services/azure-bastion/) is a fully managed Azure service which provides secure RDP and SSH access to virtual machines directly from the Azure portal. Using the Azure Bastion service removes the need to configure network settings related to RDP access.

1. In the portal, choose **Add** at the top of the resource group view.
1. In the search field, type **Bastion**.
1. Select **Bastion** in the search results.
1. Select **Create** to begin the process of creating a new Azure Bastion resource. You will notice an error message in the _Virtual network_ section as there is not yet an AzureBastionSubnet subnet. The subnet is created in the following steps. Use the settings in the table below the image:

    >[!div class="mx-imgBorder"]
    >![Start of creating Azure Bastion](<../../_media/create_bastion_basics_1_b31bdb.png>)

    | Setting      | Suggested value  | Description      |
    | ------------ | ---------------- | ---------------- |
    | _Name_ | myBastion | The name of the new Bastion resource |
    | _Region_ | North Central US | Choose a [region](https://azure.microsoft.com/regions/) near you or near other services your functions access. |
    | _Virtual network_ | myResourceGroup-vnet | The virtual network in which the Bastion resource will be created in |
    | _Subnet_ | AzureBastionSubnet | The subnet in your virtual network to which the new Bastion host resource will be deployed. You must create a subnet using the name value **AzureBastionSubnet**. This value lets Azure know which subnet to deploy the Bastion resources to. You must use a subnet of at least **/27** or larger (/27, /26, and so on). |

    > **Note**
    > For a detailed, step-by-step guide to creating an Azure Bastion resource, refer to the [Create an Azure Bastion host](https://learn.microsoft.com/en-us/azure/azure-functions/../bastion/tutorial-create-host-portal) tutorial.

1. Create a subnet in which Azure can provision the Azure Bastion host. Choosing **Manage subnet configuration** opens a new pane where you can define a new subnet.  Choose **+ Subnet** to create a new subnet.
1. The subnet must be of the name **AzureBastionSubnet** and the subnet prefix must be at least **/27**.  Select **OK** to create the subnet.

    >[!div class="mx-imgBorder"]
    >![Create subnet for Azure Bastion host](<../../_media/create_bastion_subnet_2_077f45.png>)

1. On the _Create a Bastion_ page, select the newly created **AzureBastionSubnet** from the list of available subnets.

    >[!div class="mx-imgBorder"]
    >![Create an Azure Bastion host with specific subnet](<../../_media/create_bastion_basics_2_183dec.png>)

1. Select **Review & Create**. Once validation completes, select **Create**. It will take a few minutes for the Azure Bastion resource to be created.
