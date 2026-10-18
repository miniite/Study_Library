---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/vnet_inject/01_Why_use_VNet_injection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy Azure Databricks in your Azure virtual network (VNet injection) - Why use VNet injection

[← overview](<_index.md>) · [VNet configuration →](<02_VNet_configuration.md>) · section 1/5 of [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to deploy Azure Databricks in your Azure Virtual Network, also known as VNet injection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

VNet injection deploys Azure Databricks classic compute plane resources in your own VNet, enabling:

- Private connectivity to Azure services using service endpoints or private endpoints
- On-premises access through [user-defined routes](<../udr.md>)
- Traffic inspection with network virtual appliances
- [Custom DNS configuration](<../custom_dns/_index.md>)
- Egress traffic control with additional NSG rules
- Flexible CIDR ranges (VNet: `/16` to `/24`, subnets: up to `/26`)

## Permissions requirements

**Azure permissions**: The workspace creator must have the [Network contributor role](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#network-contributor) on the VNet, or a [custom role](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles) with `Microsoft.Network/virtualNetworks/subnets/join/action` and `Microsoft.Network/virtualNetworks/subnets/write` permissions.
