---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/vnet_inject/02_VNet_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy Azure Databricks in your Azure virtual network (VNet injection) - VNet configuration

[← Why use VNet injection](<01_Why_use_VNet_injection.md>) · [Deploy and verify a workspace in your VNet →](<03_Deploy_and_verify_a_workspace_in_y.md>) · section 2/5 of [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to deploy Azure Databricks in your Azure Virtual Network, also known as VNet injection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. You must configure a VNet to deploy the Azure Databricks workspace. You can use an existing VNet or create a new one. The VNet must meet the following requirements:
   - **Region**: The VNet must reside in the same region as the Azure Databricks workspace.
   - **Subscription**: The VNet must be in the same subscription as the Azure Databricks workspace.
   - **Address space**: A CIDR block between `/16` and `/24` for the VNet. For guidance about maximum cluster nodes based on VNet size, see [Address space guidance](#address-space-guidance).
   - **Subnets**: The VNet must include two subnets dedicated to your Azure Databricks workspace:
     - A container subnet (sometimes called the private subnet)
     - A host subnet (sometimes called the public subnet)
     - Each subnet should use a CIDR block that is at least `/26`. Databricks doesn't recommend a subnet smaller than `/26`.
     - You can't share subnets across workspaces or deploy other Azure resources on the subnets used by your Azure Databricks workspace.
     - We recommend the size of the subnets match.
   - **Outbound connectivity for egress traffic**: Databricks recommends using an [Azure NAT gateway](https://learn.microsoft.com/en-us/azure/virtual-network/nat-overview) to both subnets for stable egress IPs. After March 31, 2026, new VNets require explicit outbound connectivity methods. See [secure cluster connectivity](<../secure_cluster_connectivity/_index.md>).
   - **Network security group rules**: See [Network security group rules](#nsg)

Note

When you deploy a workspace using [secure cluster connectivity](<../secure_cluster_connectivity/_index.md>), both the container subnet and host subnet use private IPs.

### Address space guidance

An Azure Databricks workspace requires two subnets in the VNet: a container subnet and a host subnet. Azure reserves [five IPs in each subnet](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq#are-there-any-restrictions-on-using-ip-addresses-within-these-subnets). Azure Databricks requires two IP addresses for each cluster node: one IP address for the host in the host subnet and one IP address for the container in the container subnet.

Consider the following when planning your address space:

- You might want to create multiple workspaces within a single VNet. Because you can't share subnets across workspaces, plan subnets that don't use the total VNet address space.
- Allocate address space for two new subnets that are within the VNet's address space and don't overlap the address space of current or future subnets in that VNet.

A workspace with a smaller virtual network can run out of IP addresses (network space) more quickly than a workspace with a larger virtual network. Use a CIDR block between `/16` and `/24` for the VNet and a CIDR block up to `/26` for the two subnets (the container subnet and the host subnet). You can create a CIDR block up to `/28` for your subnets, however, Azure Databricks does not recommend a subnet smaller than `/26`.
