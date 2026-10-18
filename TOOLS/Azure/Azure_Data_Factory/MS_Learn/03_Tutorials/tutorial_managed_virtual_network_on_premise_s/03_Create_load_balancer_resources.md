---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/03_Create_load_balancer_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Create load balancer resources

[← Create a standard load balancer](<02_Create_a_standard_load_balancer.md>) · [Create a private link service →](<04_Create_a_private_link_service.md>) · section 3/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create a backend pool

A backend address pool contains the IP addresses of the virtual (NICs) connected to the load balancer.

Create the backend address pool **myBackendPool** to include virtual machines for load-balancing internet traffic.

1. Select **All services** in the left-hand menu, select **All resources**, and then select **myLoadBalancer** from the resources list.
2. Under **Settings**, select **Backend pools**, then select **Add**.
3. On the **Add a backend pool** page, for name, type **myBackendPool**, as the name for your backend pool, and then select **Add**.

### Create a health probe

The load balancer monitors the status of your app with a health probe.

The health probe adds or removes VMs from the load balancer based on their response to health checks.

Create a health probe named **myHealthProbe** to monitor the health of the VMs.

1. Select **All services** in the left-hand menu, select **All resources**, and then select **myLoadBalancer** from the resources list.
2. Under **Settings**, select **Health probes**, then select **Add**.

    | Setting | Value |
    |:--- |:--- |
    |Name|Enter **myHealthProbe**.|
    |Protocol|Select **TCP**.|
    |Port|Enter 22.|
    |Interval|Enter **15** for number of **Interval** in seconds between probe attempts.|
    |Unhealthy threshold|Select **2** for number of **Unhealthy threshold** or consecutive probe failures that must occur before a VM is considered unhealthy.|

3. Leave the rest the defaults and select **OK**.

### Create a load balancer rule

A load balancer rule is used to define how traffic is distributed to the VMs. You define 
the frontend IP configuration for the incoming traffic and the backend IP pool to receive 
the traffic. The source and destination port are defined in the rule.

In this section, you'll create a load balancer rule:

1. Select **All services** in the left-hand menu, select **All resources**, and then select **myLoadBalancer** from the resources list.
2. Under **Settings**, select **Load-balancing rules**, then select **Add**.
3. Use these values to configure the load-balancing rule:

    | Setting | Value |
    |:--- |:--- |
    |Name|Enter **myRule**.|
    |IP Version|Select **IPv4**.|
    |Frontend IP address|Select **LoadBalancerFrontEnd**.|
    |Protocol|Select **TCP**.|
    |Port|Enter **1433**.|
    |Backend port|Enter **1433**.|
    |Backend pool|Select **myBackendPool**.|
    |Health probe|Select **myHealthProbe**.|
    |Idle timeout (minutes)|Move the slider to **15** minutes.|
    |TCP reset|Select **Disabled**.|

4. Leave the rest of the defaults and then select **OK**.
