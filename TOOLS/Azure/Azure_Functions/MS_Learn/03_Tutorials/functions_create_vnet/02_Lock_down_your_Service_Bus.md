---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_vnet/02_Lock_down_your_Service_Bus"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints - Lock down your Service Bus

[← Create a function app in a Premium plan](<01_Create_a_function_app_in_a_Premium.md>) · [Grant your function app access to Service Bus →](<03_Grant_your_function_app_access_to.md>) · section 2/5 of [Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - This tutorial shows you how to connect a function to an Azure virtual network and lock it down by using private endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create the private endpoint to lock down your Service Bus:

1. In your new Service Bus, in the menu under **Settings**, select **Networking**.

1. On the **Private endpoint connections** tab, select **Private endpoint**.

    ![Screenshot of how to go to private endpoints for the Service Bus.](<../../_media/3_navigate_private_endpoint_service_bus_7c766d.png>)

1. On the **Basics** tab, use the private endpoint settings shown in the following table.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ---------------- |
    | **Subscription** | Your subscription | The subscription in which your resources are created. |
    | **[Resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview)** | myResourceGroup | The resource group you created with your function app. |
    | **Name** | sb-endpoint | The name of the private endpoint for the service bus. |
    | **[Region](https://azure.microsoft.com/explore/global-infrastructure/geographies/)** | myFunctionRegion | The region where you created your storage account. |

1. On the **Resource** tab, use the private endpoint settings shown in the following table.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ---------------- |
    | **Subscription** | Your subscription | The subscription under which your resources are created. |
    | **Resource type** | Microsoft.ServiceBus/namespaces | The resource type for the Service Bus. |
    | **Resource** | myServiceBus | The Service Bus you created earlier in the tutorial. |
    | **Target subresource** | namespace | The private endpoint that is used for the namespace from the Service Bus. |

1. On the **Virtual Network** tab, for the **Subnet** setting, choose the inbound subnet you created.

1. Leave **DNS** and **Tags** as default, and then select **Review + create**. After validation finishes, select **Create**.
1. After the private endpoint is created, return to the **Networking** section of your Service Bus namespace and check the **Public Access** tab.
1. Ensure **Selected networks** is selected.
1. Select **+ Add existing virtual network** to add the recently created virtual network.
1. On the **Add networks** tab, use the network settings from the following table:

    | Setting | Suggested value | Description |
    | --------- | ----------------- | ------------ |
    | **Subscription** | Your subscription | The subscription under which your resources are created. |
    | **Virtual networks** | myVirtualNet | The name of the virtual network to which your function app connects. |
    | **Subnets** | functions | The name of the subnet to which your function app connects. |

1. Select **Add your client IP address** to give your current client IP access to the namespace.

    > **Note**
    > Allowing your client IP address is necessary to enable the Azure portal to [publish messages to the queue later in this tutorial](#test-your-locked-down-function-app).

1. Select **Enable** to enable the service endpoint.
1. Select **Add** to add the selected virtual network and subnet to the firewall rules for the Service Bus.
1. Select **Save** to save the updated firewall rules.

Resources in the virtual network can now communicate with the Service Bus using the private endpoint.

## Create a queue

Create the queue where your Azure Functions Service Bus trigger gets events:

1. In your Service Bus, in the menu under **Entities**, select **Queues**.

1. Select **Queue**. For the purposes of this tutorial, provide the name *queue* as the name of the new queue.

    ![Screenshot of how to create a Service Bus queue.](<../../_media/6_create_queue_66b592.png>)

1. Select **Create**.
