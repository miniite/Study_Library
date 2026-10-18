---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/05_Create_backend_servers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Create backend servers

[← Create a private link service](<04_Create_a_private_link_service.md>) · [Creating Forwarding Rule to Endpoint →](<06_Creating_Forwarding_Rule_to_Endpoi.md>) · section 5/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the upper-left side of the portal, select **Create a resource > Compute > Virtual machine**.
2. In **Create a virtual machine**, type or select the values in the **Basics** tab:

    |Setting |Value|
    |---------|--------|
    |**Project details**||
    |Subscription |Select your Azure subscription.|
    |Resource Group |Select your resource group.|
    |**Instance details**||
    |Virtual machine name  |Enter **myVM1**.|
    |Region  |Select **East US**.|
    |Availability Options  |Select **Availability zones**.|
    |Availability zone  |Select **1**.| 
    |Image  |Select **Ubuntu Server 22.04 LTS**.| 
    |Azure Spot instance  |Select **No**.| 
    |Size   |Choose VM size or take default setting.| 
    |**Administrator account**||
    |Username |Enter a username.|
    |SSH public key source  |Generate new key pair.|
    |Key pair name  |mySSHKey.|    
    |**Inbound port rules**||
    |Public inbound ports |None|   

3. Select the **Networking** tab, or select **Next: Disks**, then **Next: Networking**.
4. In the Networking tab, select or enter:

    | Setting |Value|
    |---------|--------|
    |**Network interface**||
    |Virtual network |Select your virtual network.|
    |Subnet |**be-subnet**.|
    |Public IP |Select **None**.|
    |NIC network security group |Select **None**.|
    |**Load balancing**||
    |Place this virtual machine behind an existing load balancing solution?|Select **Yes**.|
    |**Load balancing settings**||
    |Load balancing options |Select **Azure load balancing**.|
    |Select a load balancer |Select **myLoadBalancer**.|
    |Select a backend pool |Select **myBackendPool**.|    

5. Select **Review + create**.
6. Review the settings, and then select **Create**.
7. You can repeat step 1 to 6 to have more than 1 backend server VM for HA.
