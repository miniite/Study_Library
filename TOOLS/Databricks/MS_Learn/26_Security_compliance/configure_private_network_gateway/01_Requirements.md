---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/configure_private_network_gateway/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a private network gateway - Requirements

[← overview](<_index.md>) · [Set up a private network gateway →](<02_Set_up_a_private_network_gateway.md>) · section 1/4 of [Configure a private network gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Configure a private network gateway to connect Databricks serverless compute to resources in your virtual network and on-premises networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you create a private network gateway, make sure you have the following:

- An Azure Databricks account on the Premium plan tier, with at least one workspace that has serverless compute enabled.
- Azure Databricks account admin privileges.
- Permission in your Azure subscription to delegate a subnet to `Microsoft.Databricks/workspaces` in your target VNet.
- A VNet with a dedicated subnet (a `/28` CIDR block or larger) available for the gateway. This subnet must not be used by any other Azure resource, and must be in the same region as your NCC and workspaces.
- The subscription ID of the VNet that contains the delegated subnet must be in the same Microsoft Entra ID tenant as the subscription ID of your Azure Databricks workspaces.
- If you use custom DNS, the IP address of a DNS resolver that is reachable from the gateway subnet.

Private network gateway is available in the following Azure regions during Public Preview: `australiaeast`, `brazilsouth`, `canadacentral`, `centralindia`, `centralus`, `eastasia`, `eastus`, `eastus2`, `francecentral`, `germanywestcentral`, `japaneast`, `koreacentral`, `northcentralus`, `northeurope`, `southcentralus`, `southeastasia`, `swedencentral`, `switzerlandnorth`, `uaenorth`, `uksouth`, `westcentralus`, `westeurope`, `westus`, `westus2`, and `westus3`. The gateway and its subnet must be in the same region as the NCC.
