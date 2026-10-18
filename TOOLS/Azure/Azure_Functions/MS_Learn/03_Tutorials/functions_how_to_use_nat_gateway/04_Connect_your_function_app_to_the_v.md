---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_how_to_use_nat_gateway/04_Connect_your_function_app_to_the_v"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway - Connect your function app to the virtual network

[← Create a function app in a Premium plan](<03_Create_a_function_app_in_a_Premium.md>) · [Create an HTTP trigger function →](<05_Create_an_HTTP_trigger_function.md>) · section 4/8 of [Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - A step-by-step tutorial that shows you how to configure NAT for a function connected to an Azure virtual network
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can now connect your function app to the virtual network.

1. In your function app, select **Networking** in the left menu, then under **VNet Integration**, select **Click here to configure**.

    ![Choose networking in the function app](<../../_media/networking_0_5eba21.png>)

1. On the **VNET Integration** page, select **Add VNet**.

1. In **Network Feature Status**, use the settings in the table below the image:

    ![Define the function app virtual network](<../../_media/networking_3_9e027e.png>)

    | Setting      | Suggested value  | Description      |
    | ------------ | ---------------- | ---------------- |
    | **Virtual Network** | MyResourceGroup-vnet | This virtual network is the one you created earlier. |
    | **Subnet** | Create New Subnet | Create a subnet in the virtual network for your function app to use. VNet Integration must be configured to use an empty subnet. |
    | **Subnet name** | Function-Net | Name of the new subnet. |
    | **Virtual network address block** | 10.10.0.0/16 | You should only have one address block defined. |
    | **Subnet Address Block** | 10.10.2.0/24   | The subnet size restricts the total number of instances that your Premium plan function app can scale out to. This example uses a `/24` subnet with 254 available host addresses. This subnet is over-provisioned, but easy to calculate. |

1. Select **OK** to add the subnet. Close the **VNet Integration** and **Network Feature Status** pages to return to your function app page.

The function app can now access the virtual network. When connectivity is enabled, the [`vnetrouteallenabled`](<../../11_Reference/functions_app_settings/29_vnetContentShareEnabled.md#vnetrouteallenabled>) site setting is set to `1`. You must have either this site setting or the legacy [`WEBSITE_VNET_ROUTE_ALL`](<../../11_Reference/functions_app_settings/_index.md>) application setting set to `1`.

Next, you'll add an HTTP-triggered function to the function app.
