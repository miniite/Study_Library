---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/on_prem_network/02_Optional_configuration_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Azure Databricks workspace to your on-premises network - Optional configuration steps

[← Requirements + Set up on-premises connectivity](<01_Requirements_Set_up_on_premises_co.md>) · [overview ↑](<_index.md>) · section 2/2 of [Connect your Azure Databricks workspace to your on-premises network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to connect your Azure Databricks workspace to your on-premises network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Option: Route Azure Databricks traffic using a virtual appliance or firewall

You can filter all outgoing traffic from Azure Databricks cluster nodes using a firewall or DLP appliance, such as Azure Firewall, Palo Alto, or Barracuda. This allows you to inspect outgoing traffic to satisfy security policies, and to add a single NAT-like public IP or CIDR for all clusters to an allow list.

Adjust these steps as needed for your firewall or DLP appliance:

1. Set up a virtual appliance or firewall within the transit VNet, using the instructions in [Create an NVA](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-create-route-table-portal#create-an-nva).

   If you need a single firewall configuration for multiple workspaces, you can create the firewall in a secure or DMZ subnet within the Azure Databricks VNet, which is separate from existing private and public subnets.
2. Create an additional route in the [custom route table](#create-routes) to 0.0.0.0/0.

   - Set the Next hop type to “Virtual Appliance”.
   - Set the Next hop address.

     Don't remove the routes you created in [Create user-defined routes and associate them with your Azure Databricks virtual network subnets](#create-routes), with one exception: If all Blob traffic needs to be routed through the firewall, you can remove the routes for Blob traffic.
3. If you use the secure or DMZ subnet approach, you can create an additional route table associated solely with the DMZ subnet. In that route table, create a route to 0.0.0.0.

   Set that route's Next hop type to Internet if traffic is destined for a public network, or to Virtual Network Gateway if traffic is destined for an on-premises network.
4. Configure allow and deny rules in the firewall appliance.

   If you removed the routes for Blob storage, add those routes to the allow list in the firewall.

   If your clusters depend on public repositories, such as operating system repositories or container registries, add those to the allow list.

   For information about allow lists, see [User-defined route settings for Azure Databricks](<../udr.md>).

### Option: Configure custom DNS

You can use custom DNS with Azure Databricks workspaces [deployed in your own virtual network](<../vnet_inject/_index.md>). For the recommended configuration, common misconfigurations, and troubleshooting steps, see [Custom DNS best practices for Azure Databricks workspace virtual networks](<../custom_dns/_index.md>).

Important

To resolve the IP addresses for Azure artifacts, you must configure your custom DNS to forward these requests to the Azure recursive resolver.

For general Azure guidance about custom DNS for a virtual network, see the following Microsoft articles:

- [Name resolution that uses your own DNS server](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances#name-resolution-that-uses-your-own-dns-server)
- [Specify DNS servers](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances#specify-dns-servers)
