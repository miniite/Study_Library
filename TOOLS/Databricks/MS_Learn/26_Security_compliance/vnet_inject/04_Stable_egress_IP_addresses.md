---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/vnet_inject/04_Stable_egress_IP_addresses"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy Azure Databricks in your Azure virtual network (VNet injection) - Stable egress IP addresses

[← Deploy and verify a workspace in your VNet](<03_Deploy_and_verify_a_workspace_in_y.md>) · [Network security group rules →](<05_Network_security_group_rules.md>) · section 4/5 of [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to deploy Azure Databricks in your Azure Virtual Network, also known as VNet injection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For workspaces with [secure cluster connectivity](<../secure_cluster_connectivity/_index.md>) and VNet injection, Databricks recommends configuring a stable egress public IP. Stable IPs enable external allow lists for services like Salesforce and [IP access lists](<../ip_access_list_workspace.md>).

Warning

After March 31, 2026, new Azure VNets default to private configurations without outbound internet access. New Azure Databricks workspaces require explicit outbound connectivity methods such as a NAT Gateway. Existing workspaces are not affected. See [Microsoft's announcement](https://azure.microsoft.com/updates?id=default-outbound-access-for-vms-in-azure-will-be-retired-transition-to-a-new-method-of-internet-access).

To configure a stable egress IP, see [Egress with VNet injection](<../secure_cluster_connectivity/_index.md>).
