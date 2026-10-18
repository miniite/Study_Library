---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/02_Create_a_standard_load_balancer"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Create a standard load balancer

[← Prerequisites](<01_Prerequisites.md>) · [Create load balancer resources →](<03_Create_load_balancer_resources.md>) · section 2/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the portal to create a standard internal load balancer.

1. On the top left-hand side of the screen, select **Create a resource > Networking > Load Balancer**.
2. In the **Basics** tab of the **Create load balancer** page, enter, or select the following information:

    | Setting | Value |
    |:--- |:--- |
    |Subscription|Select your subscription.|
    |Resource group|Select your resource group.|
    |Name|Enter **myLoadBalancer**.|
    |Region|Select **East US**.|
    |Type|Select **Internal**.|
    |SKU|Select **Standard**.|
    |Virtual network|Select your virtual network.|
    |Subnet|Select **fe-subnet** created in the previous step.|
    |IP address assignment|Select **Dynamic**.|
    |Availability zone|Select **Zone-redundant**.|

3. Accept the defaults for the remaining settings, and then select **Review + create**.
4. In the **Review + create** tab, select **Create**.

    ![Screenshot that shows the step to create standard load balancer.](<../../_media/create_load_balancer_514282.png>)
