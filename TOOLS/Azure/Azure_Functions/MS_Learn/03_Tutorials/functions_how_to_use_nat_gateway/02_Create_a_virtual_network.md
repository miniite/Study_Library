---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_how_to_use_nat_gateway/02_Create_a_virtual_network"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway - Create a virtual network

[← Topology](<01_Topology.md>) · [Create a function app in a Premium plan →](<03_Create_a_function_app_in_a_Premium.md>) · section 2/8 of [Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - A step-by-step tutorial that shows you how to configure NAT for a function connected to an Azure virtual network
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. From the Azure portal menu, select **Create a resource**. From the Azure Marketplace, select **Networking** > **Virtual network**.

1. In **Create virtual network**, enter or select the settings specified as shown in the following table:

    | Setting | Value |
    | ------- | ----- |
    | Subscription | Select your subscription.|
    | Resource group | Select **Create new**, enter *myResourceGroup*, then select **OK**. |
    | Name | Enter *myResourceGroup-vnet*. |
    | Location | Select **East US**.|

1. Select **Next: IP Addresses**, and for **IPv4 address space**, enter *10.10.0.0/16*.

1. Select **Add subnet**, then enter *Tutorial-Net* for **Subnet name** and *10.10.1.0/24* for **Subnet address range**.

    ![IP Addresses tab for creating a vnet](<../../_media/create_vnet_2_ip_space_48ea2a.png>)

1. Select **Add**, then select **Review + create**. Leave the rest as default and select **Create**.

1. In **Create virtual network**, select **Create**.

Next, you create a function app in the [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>). This plan provides serverless scale while supporting virtual network integration.
