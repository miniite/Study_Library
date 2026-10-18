---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_how_to_use_nat_gateway/07_Create_NAT_gateway"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway - Create NAT gateway

[← Create public IP](<06_Create_public_IP.md>) · [Clean up resources →](<08_Clean_up_resources.md>) · section 7/8 of [Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - A step-by-step tutorial that shows you how to configure NAT for a function connected to an Azure virtual network
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now, let's create the NAT gateway. When you start with the [previous virtual networking tutorial](<../functions_create_vnet/_index.md>), `Function-Net` was the suggested subnet name and `MyResourceGroup-vnet` was the suggested virtual network name in that tutorial.

1. From your resource group, select **Add**, search the Azure Marketplace for **NAT gateway**, and select **Create**. Use the settings in the table below the image to populate the **Basics** tab:

    ![Create NAT gateway](<../../_media/create_nat_1_basics_9041e7.png>)

    | Setting      | Suggested value  |
    | ------------ | ---------------- |  
    | **Subscription** | Your subscription | 
    | **Resource group** | myResourceGroup (or name you assigned to your resource group) |
    | **NAT gateway name** | myNatGateway |
    | **Region** | East US (or location you assigned to your other resources) |
    | **Availability Zone** | None |

1. Select **Next: Outbound IP**. In the **Public IP addresses** field, select the previously created public IP address. Leave **Public IP Prefixes** unselected.

1. Select **Next: Subnet**. Select the *myResourceGroup-vnet* resource in the **Virtual network** field and *Function-Net* subnet.

    ![Select subnet](<../../_media/create_nat_3_subnet_918127.png>)

1. Select **Review + Create** then **Create** to submit the deployment.

Once the deployment completes, the NAT gateway is ready to route traffic from your function app subnet to the Internet.

## Verify new outbound IPs

Repeat [the steps earlier](#verify-current-outbound-ips) to run the function again. You should now see the outbound IP address that you configured in the NAT shown in the function output.
