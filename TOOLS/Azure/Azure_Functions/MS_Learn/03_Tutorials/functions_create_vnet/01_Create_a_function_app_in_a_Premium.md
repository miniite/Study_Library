---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_vnet/01_Create_a_function_app_in_a_Premium"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints - Create a function app in a Premium plan

[← overview](<_index.md>) · [Lock down your Service Bus →](<02_Lock_down_your_Service_Bus.md>) · section 1/5 of [Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - This tutorial shows you how to connect a function to an Azure virtual network and lock it down by using private endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create a C# function app in an [Elastic Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>), which supports networking capabilities such as virtual network integration on create along with serverless scale. This tutorial uses C# and Windows. Other languages and Linux are also supported.

1. On the Azure portal menu or the **Home** page, select **Create a resource**.

1. On the **New** page, select **Web** > **Function App**.

1. On the hosting options page, select **Functions Premium**.

1. On the **Basics** page, use the following table to configure the function app settings.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **Subscription** | Your subscription | Subscription under which this new function app is created. |
    | **[Resource Group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview)** | myResourceGroup | Name for the new resource group where you create your function app. |
    | **Function App name** | Globally unique name | Name that identifies your new function app. Valid characters are `a-z` (case insensitive), `0-9`, and `-`. |
    | **Publish** | Code | Choose to publish code files or a Docker container. |
    | **Runtime stack** | .NET | This tutorial uses .NET. |
    | **Version** | 8 (LTS), Isolated worker model | This tutorial uses .NET 8.0 running in the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>). |
    | **Region** | Preferred region | Choose a [region](https://azure.microsoft.com/explore/global-infrastructure/geographies/) near you or near other services that your functions access. |
    | **Operating system** | Windows | This tutorial uses Windows but also works for Linux. |
    | **[Plan](<../../01_Overview_and_Resources/functions_scale/_index.md>)** | Functions Premium | Hosting plan that defines how resources are allocated to your function app. By default, when you select **Premium**, a new App Service plan is created. The default **Sku and size** is **EP1**, where *EP* stands for _elastic premium_. For more information, see the list of [Premium SKUs](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/04_Premium_plan_settings.md#available-instance-skus>).<br/><br/>When you run JavaScript functions on a Premium plan, choose an instance that has fewer vCPUs. For more information, see [Choose single-core Premium plans](<../../04_Languages_and_Development/functions_reference_node/_index.md>). |

1. On the **Storage** page, enter the following settings.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **[Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-create)** | Globally unique name | Create a storage account used by your function app. Storage account names must be between 3 and 24 characters long. They might contain numbers and lowercase letters only. You can also use an existing account that isn't restricted by firewall rules and meets the [storage account requirements](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>). When you use Functions with a locked down storage account, you need a v2 storage account. This version is the default storage version created when creating a function app with networking capabilities through the Azure portal. |

1. On the **Networking** page, enter the following settings.

    > **Note**
    > Some of these settings aren't visible until other options are selected.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **Enable public access** | Off | Deny public network access blocks all incoming traffic except that comes from private endpoints. |
    | **Enable network injection** | On | The ability to configure your application with virtual network integration at creation appears in the portal window after this option is switched to **On**. |
    | **Virtual Network** | Create New | Select the **Create New** field. In the pop-out screen, provide a name for your virtual network and select **Ok**. Options to restrict inbound and outbound access to your function app on create are displayed. You must explicitly enable virtual network integration in the **Outbound access** portion of the window to restrict outbound access. |

    Enter the following settings for the **Inbound access** section. This step creates a private endpoint on your function app.

    > **Tip**
    > To continue interacting with your function app from the Azure portal, you need to add your local computer to the virtual network. If you don't wish to restrict inbound access, skip this step.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **Enable private endpoints** | On | The ability to configure your application with virtual network integration at creation appears in the portal after this option is enabled. |
    | **Private endpoint name** | myInboundPrivateEndpointName | Name that identifies your new function app private endpoint. |
    | **Inbound subnet** | Create New | This option creates a new subnet for your inbound private endpoint. Multiple private endpoints might be added to a singular subnet. Provide a **Subnet Name**. The **Subnet Address Block** might be left at the default value. Select **Ok**. To learn more about subnet sizing, see [Subnets](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>). |
    | **DNS** | Azure Private DNS Zone | This value indicates which DNS server your private endpoint uses. In most cases if you're working within Azure, Azure Private DNS Zone is the DNS zone you should use as using **Manual** for custom DNS zones have increased complexity. |

    Enter the following settings for the **Outbound access** section. This step integrates your function app with a virtual network on creation. It also exposes options to create private endpoints on your storage account and restrict your storage account from network access on create. When function app is virtual network integrated, all outbound traffic by default goes [through the virtual network](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-vnet-integration#how-regional-virtual-network-integration-works).

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **Enable VNet Integration** | On | This setting integrates your function app with a virtual network on create and direct all outbound traffic through the virtual network. |
    | **Outbound subnet** | Create new | This setting creates a new subnet for your function app's virtual network integration. A function app can only be virtual network integrated with an empty subnet. Provide a **Subnet Name**. The **Subnet Address Block** might be left at the default value. Select **Ok**. The option to create **Storage private endpoints** is displayed. To use your function app with virtual networks, you need to join it to a subnet. |

    Enter the following settings for the **Storage private endpoint** section. This step creates private endpoints for the blob, queue, file, and table endpoints on your storage account on create. This approach effectively integrates your storage account with the virtual network.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **Add storage private endpoint** | On | The ability to configure your application with virtual network integration at creation is displayed in the portal after this option is enabled. |
    | **Private endpoint name** | myInboundPrivateEndpointName | Name that identifies your storage account private endpoint. |
    | **Private endpoint subnet** | Create New | This setting creates a new subnet for your inbound private endpoint on the storage account. Multiple private endpoints might be added to a singular subnet. Provide a **Subnet Name**. The **Subnet Address Block** might be left at the default value. Select **Ok**. |
    | **DNS** | Azure Private DNS Zone | This value indicates which DNS server your private endpoint uses. In most cases if you're working within Azure, Azure Private DNS Zone is the DNS zone you should use as using **Manual** for custom DNS zones will have increased complexity. |

1. On the **Monitoring** page, enter the following settings.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **[Application Insights](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>)** | Default | Create an Application Insights resource of the same app name in the nearest supported region. Expand this setting if you need to change the **New resource name** or store your data in a different **Location** in an [Azure geography](https://azure.microsoft.com/explore/global-infrastructure/geographies/). |

1. On the **Advanced** page, enable the following setting.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **System assigned identity** | On | Enables a system-assigned managed identity for the function app, which you use later to connect to Service Bus without connection strings. |

1. Select **Review + create** to review the app configuration selections.

1. On the **Review + create** page, review your settings. Then select **Create** to create and deploy the function app.

1. In the upper-right corner of the portal, select the **Notifications** icon and watch for the **Deployment succeeded** message.

1. Select **Go to resource** to view your new function app. You can also select **Pin to dashboard**. Pinning makes it easier to return to this function app resource from your dashboard.

Keep these considerations in mind when creating and deploying your app:

- When you create a Premium plan function app in the portal with a storage account that uses private endpoints, the portal automatically sets the `vnetContentShareEnabled` site property to `true`. This property ensures that traffic to the Azure Files content share, used to scale-out a Premium plan app, is routed through the virtual network. For more information, see the [vnetContentShareEnabled](<../../11_Reference/functions_app_settings/29_vnetContentShareEnabled.md#vnetcontentshareenabled>) site property reference. For automated deployments, you must explicitly set this site property in your deployment template. For more information, see [Secured deployments](<../../04_Languages_and_Development/functions_infrastructure_as_code/13_Secured_deployments.md#secured-deployments>).

- Some deployments might occasionally fail to create the private endpoints in the storage account with the error `StorageAccountOperationInProgress`. This failure occurs even though the function app itself gets created successfully. When you encounter such an error, delete the function app and retry the operation. You can instead create the private endpoints on the storage account manually.

### Create a Service Bus

Next, you create a Service Bus instance that is used to test the functionality of your function app's network capabilities in this tutorial.

1. On the Azure portal menu or the **Home** page, select **Create a resource**.

1. On the **New** page, search for *Service Bus*. Then select **Create**.

1. On the **Basics** tab, use the following table to configure the Service Bus settings. All other settings can use the default values.

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ---------------- |
    | **Subscription** | Your subscription | The subscription in which your resources are created. |
    | **[Resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview)** | myResourceGroup | The resource group you created with your function app. |
    | **Namespace name** | myServiceBus | The name of the Service Bus instance for which the private endpoint is enabled. |
    | **[Location](https://azure.microsoft.com/explore/global-infrastructure/geographies/)** | myFunctionRegion | The region where you created your function app. |
    | **Pricing tier** | Premium | Choose this tier to use private endpoints with Azure Service Bus. |

1. Select **Review + create**. After validation finishes, select **Create**.
