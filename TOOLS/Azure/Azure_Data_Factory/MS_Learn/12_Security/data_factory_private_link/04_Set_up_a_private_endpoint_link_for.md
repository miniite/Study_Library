---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_factory_private_link/04_Set_up_a_private_endpoint_link_for"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Private Link for Azure Data Factory - Set up a private endpoint link for Data Factory

[← DNS changes for private endpoints](<03_DNS_changes_for_private_endpoints.md>) · [overview ↑](<_index.md>) · section 4/4 of [Azure Private Link for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about how Azure Private Link works in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you'll set up a private endpoint link for Data Factory.

You can choose whether to connect your self-hosted IR to Data Factory by selecting **Public endpoint** or **Private endpoint** during the Data Factory creation step, shown here:

![Screenshot that shows blocking public access of self-hosted IR.](<../../_media/disable_public_access_shir_84806e.png>)

You can change the selection any time after creation from the Data Factory portal page on the **Networking** pane. After you enable **Private endpoint** there, you must also add a private endpoint to the data factory.

A private endpoint requires a virtual network and subnet for the link. In this example, a virtual machine within the subnet is used to run the self-hosted IR, which connects via the private endpoint link.

### Create a virtual network

If you don't have an existing virtual network to use with your private endpoint link, you must create one and assign a subnet.

1. Sign in to the [Azure portal](https://portal.azure.com).
1. In the upper-left corner of the screen, select **Create a resource** > **Networking** > **Virtual network** or search for **Virtual network** in the search box.

1. In **Create virtual network**, enter or select this information on the **Basics** tab:

    | **Setting**          | **Value**                                                           |
    |------------------|-----------------------------------------------------------------|
    | **Project details**  |                                                                 |
    | Subscription     | Select your Azure subscription.                                 |
    | Resource group   | Select a resource group for your virtual network. |
    | **Instance details** |                                                                 |
    | Name             | Enter a name for your virtual network. |
    | Region           | *Important:* Select the same region your private endpoint uses. |

1. Select the **IP Addresses** tab or select **Next: IP Addresses** at the bottom of the page.

1. On the **IP Addresses** tab, enter this information:

    | Setting            | Value                      |
    |--------------------|----------------------------|
    | IPv4 address space | Enter **10.1.0.0/16**. |

1. Under **Subnet name**, select the word **default**.

1. In **Edit subnet**, enter this information:

    | Setting            | Value                      |
    |--------------------|----------------------------|
    | Subnet name | Enter a name for your subnet. |
    | Subnet address range | Enter **10.1.0.0/24**. |

1. Select **Save**.

1. Select the **Review + create** tab or select the **Review + create** button.

1. Select **Create**.

### Create a virtual machine for the self-hosted IR

You must also create or assign an existing virtual machine to run the self-hosted IR in the new subnet created in the preceding steps.

1. In the upper-left corner of the portal, select **Create a resource** > **Compute** > **Virtual machine** or search for **Virtual machine** in the search box.

1. In **Create a virtual machine**, enter or select the values on the **Basics** tab:

    | Setting | Value                                          |
    |-----------------------|----------------------------------|
    | **Project details** |  |
    | Subscription | Select your Azure subscription. |
    | Resource group | Select a resource group. |
    | **Instance details** |  |
    | Virtual machine name | Enter a name for the virtual machine. |
    | Region | Select the region you used for your virtual network. |
    | Availability options | Select **No infrastructure redundancy required**. |
    | Image | Select **Windows Server 2019 Datacenter - Gen1**, or any other Windows image that supports the self-hosted IR. |
    | Azure spot instance | Select **No**. |
    | Size | Choose the VM size or use the default setting. |
    | **Administrator account** |  |
    | Username | Enter a username. |
    | Password | Enter a password. |
    | Confirm password | Reenter the password. |

1. Select the **Networking** tab, or select **Next: Disks** > **Next: Networking**.
  
1. On the **Networking** tab, select or enter:

    | Setting | Value |
    |-|-|
    | **Network interface** |  |
    | Virtual network | Select the virtual network you created. |
    | Subnet | Select the subnet you created. |
    | Public IP | Select **None**. |
    | NIC network security group | **Basic**.|
    | Public inbound ports | Select **None**. |

1. Select **Review + create**.
1. Review the settings, and then select **Create**.

### Create a private endpoint

Finally, you must create a private endpoint in your data factory.

1. On the Azure portal page for your data factory, select **Networking** > **Private endpoint connections** and then select **+ Private endpoint**.

   ![Screenshot that shows the Private endpoint connections pane used for creating a private endpoint.](<../../_media/create_private_endpoint_f2c532.png>)

1. On the **Basics** tab of **Create a private endpoint**, enter or select this information:

    | Setting | Value |
    | ------- | ----- |
    | **Project details** | |
    | Subscription | Select your subscription. |
    | Resource group | Select a resource group. |
    | **Instance details** |  |
    | Name  | Enter a name for your endpoint. |
    | Region | Select the region of the virtual network you created. |

1. Select the **Resource** tab or the **Next: Resource** button at the bottom of the screen.

1. In **Resource**, enter or select this information:

    | Setting | Value |
    | ------- | ----- |
    | Connection method | Select **Connect to an Azure resource in my directory**. |
    | Subscription | Select your subscription. |
    | Resource type | Select **Microsoft.Datafactory/factories**. |
    | Resource | Select your data factory. |
    | Target sub-resource | If you want to use the private endpoint for command communications between the self-hosted IR and Data Factory, select **datafactory** as **Target sub-resource**. If you want to use the private endpoint for authoring and monitoring the data factory in your virtual network, select **portal** as **Target sub-resource**.|

1. Select the **Configuration** tab or the **Next: Configuration** button at the bottom of the screen.

1. In **Configuration**, enter or select this information:

    | Setting | Value |
    | ------- | ----- |
    | **Networking** |  |
    | Virtual network | Select the virtual network you created. |
    | Subnet | Select the subnet you created. |
    | **Private DNS integration** |  |
    | Integrate with private DNS zone | Leave the default of **Yes**. |
    | Subscription | Select your subscription. |
    | Private DNS zones | Leave the default value in both **Target sub-resources**:  1. datafactory: **(New) privatelink.datafactory.azure.net**. 2. portal: **(New) privatelink.adf.azure.com**.|

1. Select **Review + create**.

1. Select **Create**.

## Restrict access for Data Factory resources by using Private Link

If you want to restrict access for Data Factory resources in your subscriptions by Private Link, follow the steps in [Use portal to create a private link for managing Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/create-private-link-access-portal).

## Known issue

You're unable to access each PaaS resource when both sides are exposed to Private Link and a private endpoint. This issue is a known limitation of Private Link and private endpoints.

For example, customer A is using a private link to access the portal of data factory A in virtual network A. When data factory A doesn't block public access, customer B can access the portal of data factory A in virtual network B via public. But when customer B creates a private endpoint against data factory B in virtual network B, then customer B can't access data factory A via public in virtual network B anymore.

## Related content

- [Create a data factory by using the Azure Data Factory UI](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
- [Introduction to Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>)
- [Visual authoring in Azure Data Factory](<../../13_Authoring_Deployment_and_Scenarios/author_visually.md>)
