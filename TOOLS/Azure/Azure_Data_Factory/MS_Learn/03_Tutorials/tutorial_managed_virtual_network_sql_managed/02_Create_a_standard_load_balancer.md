---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_sql_managed/02_Create_a_standard_load_balancer"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access SQL Managed Instance from Data Factory Managed VNET using Private Endpoint - Create a standard load balancer

[← Prerequisites](<01_Prerequisites.md>) · [Create load balancer resources →](<03_Create_load_balancer_resources.md>) · section 2/7 of [Tutorial: How to access SQL Managed Instance from Data Factory Managed VNET using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - This tutorial provides steps for using the Azure portal to setup Private Link Service and access SQL Managed Instance from Managed VNET using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the portal to create a standard internal load balancer.

1. In the search bar at the top of the portal, search for and select **Load Balancers** in the **Services** section of the search pane.
2. On the **Load balancing** services page, Select **Create** to create a new load balancer.
3. On the **Basics** tab of the **Create load balancer** page, enter, or select the following details:

    | Setting | Value |
    |:--- |:--- |
    |Subscription|Select your subscription.|
    |Resource group|Select your resource group.|
    |Name|Enter **myLoadBalancer**.|
    |Region|Select **East US**.|
    |SKU|Select **Standard**.|
    |Type|Select **Internal**.|

4. On the **Frontend IP configuration** tab of the **Create load balancer** page, select **Add a frontend IP configuration**, and then enter, or select the following details on the **Add frontend IP address** configuration pane:

    | Setting | Value |
    |:--- |:--- |
    |Frontend IP name|Enter a name for your frontend IP|
    |Virtual network|Select your virtual network.|
    |Subnet|Select **fe-subnet** created in the previous step.|
    |IP address assignment|Select **Dynamic**.|
    |Availability zone|Select **Zone-redundant**.|

5. Accept the defaults for the remaining settings, and then select **Review + create**.
6. In the **Review + create** tab, select **Create**.
