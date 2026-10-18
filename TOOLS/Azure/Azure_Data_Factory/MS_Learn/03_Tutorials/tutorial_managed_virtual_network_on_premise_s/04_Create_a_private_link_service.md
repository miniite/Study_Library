---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/04_Create_a_private_link_service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Create a private link service

[← Create load balancer resources](<03_Create_load_balancer_resources.md>) · [Create backend servers →](<05_Create_backend_servers.md>) · section 4/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you'll create a Private Link service behind a standard load balancer.

1. On the upper-left part of the page in the Azure portal, select **Create a resource**.
2. Search for **Private Link** in the **Search the Marketplace** box.
3. Select **Create**.
4. In **Overview** under **Private Link Center**, select the blue **Create private link service** button.
5. In the **Basics** tab under **Create private link service**, enter, or select the following 
information:

    |Setting |Value |
    |---------|--------|
    |**Project details**||
    |Subscription |Select your subscription.|
    |Resource Group |Select your resource group.|
    |**Instance details**||
    |Name  |Enter **myPrivateLinkService**.|
    |Region  |Select **East US**.|

6. Select the **Outbound settings** tab or select **Next: Outbound settings** at the 
bottom of the page.
7. In the **Outbound settings** tab, enter or select the following information:

    | Setting | Value |
    |:--- |:--- |
    |Load balancer|Select **myLoadBalancer**.|
    |Load balancer frontend IP address|Select **LoadBalancerFrontEnd**.|
    |Source NAT subnet|Select **pls-subnet**.|
    |Enable TCP proxy V2|Leave the default of **No**.|
    |**Private IP address settings**||
    |Leave the default settings.||

8. Select the **Access security** tab or select **Next: Access security** at the bottom of 
the page.
9. Leave the default of **Role-based access control only** in the **Access security** tab.
10. Select the **Tags** tab or select **Next: Tags** at the bottom of the page.
11. Select the **Review + create** tab or select **Next: Review + create** at the bottom of 
the page.
12. Select **Create** in the **Review + create** tab.
