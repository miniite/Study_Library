---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/private_network_gateway"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private network gateway

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use a private network gateway to connect serverless compute to resources in your virtual network and connected networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can manage access to this feature from the account console **Previews** page. See  [Manage account-level previews](<../25_Administration/manage_previews.md#account>).

Note

Private network gateway requires the [Premium plan](https://databricks.com/product/pricing/platform-addons). Billing for private network gateway begins on or after December 1, 2026. See also [Billing for private network gateway](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#private-network-gateway-billing).

A private network gateway connects Azure Databricks serverless compute to one or more resources in your VNet through a single managed gateway.



After you delegate one subnet in your VNet to Azure Databricks, your serverless environment can reach the resources that subnet can, including networks transitively connected to your VNet such as on-premises systems over ExpressRoute or a VPN.

Databricks recommends creating a new subnet dedicated to the private network gateway and delegating it to Azure Databricks. Make sure the subnet has downstream connectivity to all the resource targets you intend to reach through the gateway.

A private network gateway complements Private Link rather than replacing it:

- Use a Private Link private endpoint rule for a direct, private connection to a specific cloud-managed resource, such as object storage.
- Use a private network gateway to reach resources in your VNet or a connected network, or to route serverless egress through your own firewall or a dedicated egress path.

To set up a private network gateway, see [Configure a private network gateway](<configure_private_network_gateway/_index.md>).

## Overview

A private network gateway addresses several serverless connectivity needs with a single setup:

- **Broad connectivity without per-resource onboarding.** Reach many resources in your VNet, or on-premises systems over a connected ExpressRoute or VPN, without configuring a separate private endpoint for each resource.
- **Egress through your own security appliances.** Route serverless egress through your own firewall or network security appliance, such as Palo Alto or your cloud provider's firewall service, for content inspection before traffic leaves your network.
- **Stable, identifiable source IP addresses.** Send serverless egress from your own set of IP addresses, so downstream systems can identify the traffic at the network layer. This is useful for secure allowlisting in multi-tenant environments.

You can also use a private network gateway to control how serverless compute reaches the internet:

- Firewall serverless internet access through your own security appliances.
- Reach the internet from your own dedicated set of IP addresses.

## How it works

When you create a private network gateway, Azure Databricks injects the gateway into the subnet you delegated to `Microsoft.Databricks/workspaces` in your VNet. Serverless traffic to the destinations you configure flows through the gateway into your VNet and onward to any network your VNet routes to, including transitively connected networks such as on-premises systems over ExpressRoute or a VPN.

Azure Databricks evaluates outbound serverless traffic against your configured network paths in priority order, using the first path that matches each connection's destination:

| Priority | Path | Applies to |
| --- | --- | --- |
| 1 | Private endpoint rules (Private Link) | Traffic to a specific cloud-managed resource that has a private endpoint rule. |
| 2 | AWS: gateway endpoints for Amazon S3 and DynamoDB. Azure: service endpoints. | Traffic that matches those endpoints, which stays on the cloud provider's backbone and can't be overridden by the gateway. |
| 3 | Private network gateway | The destinations you configure in `SPECIFIC_DESTINATIONS` mode, or all remaining egress in `ALL_TRAFFIC` mode. |
| 4 | Default Azure Databricks serverless egress | All other outbound traffic. |

Azure service endpoints only reach public-facing Azure PaaS resources. They don't cover private-only resources. Blob storage always routes through the Azure service endpoint path and can't be overridden by a private network gateway.

A private network gateway works with your existing serverless networking as follows:

- **Reuses your existing NCC:** A private network gateway reuses your existing [network connectivity configuration (NCC)](<serverless_network_security.md#ncc>) rather than introducing a new object model. An NCC is an account-level object that manages serverless networking. After you create a private network gateway inside an NCC and attach that NCC to your workspaces, the serverless products in those workspaces can use the gateway automatically.
- **Egress controls allow gateway destinations automatically:** When you configure a private network gateway in `SPECIFIC_DESTINATIONS` mode, Azure Databricks automatically allows the destinations you specify in your serverless egress control. You don't need to add them to your network policy separately. This mirrors how domains added as Private Link entries for a network load balancer are implicitly allowlisted. If your private network gateway is in `ALL_TRAFFIC` mode, however, you must explicitly add all the destinations you intend to connect to through the gateway to your egress network policy. For more information, see [What is serverless egress control?](<network_policies.md>).
- **Private endpoint rules take precedence:** If a private endpoint rule exists for a specific resource, traffic to that resource always uses the private endpoint rather than the private network gateway, even in `ALL_TRAFFIC` mode.

Note

A private network gateway connects to resources in your VNet and transitively connected networks. It does not connect to cloud-managed services that are reached through gateway VPC endpoints.

## Traffic modes

A gateway routes traffic in one of two modes, set by `traffic_mode` when you create it.

- **`SPECIFIC_DESTINATIONS`.** Routes only the DNS names you list in `destinations` through the gateway. All other traffic follows existing routing rules. This mode is recommended for most use cases because it gives fine-grained control without affecting unrelated traffic.
- **`ALL_TRAFFIC`.** Routes all outbound traffic from serverless compute through the gateway, except traffic that matches a more specific route such as Private Link. Use this mode when you need all egress to pass through your own firewall or security appliance.

Destination suffix matching is supported for `SPECIFIC_DESTINATIONS` mode: for example, specifying `mydb.contoso.com` also matches `sub.mydb.contoso.com`.

## Limitations

The following limitations apply during the preview:

- The gateway and its subnet must be in the same region as the NCC.
- You can configure the gateway using the account console, the Networking v1 REST API, or Terraform.
- Azure gateways support bandwidth tiers of 10, 30, 50, and 100 Gbps. The account console initially selects 30 Gbps.
- A gateway connects to resources in your VNet and transitively connected networks. It does not connect to cloud-hosted services, such as Azure Data Lake Storage, that use service endpoints.
- A gateway supports serverless Azure Databricks Runtime products and AI services.
- An NCC supports at most two gateways. A gateway supports at most two DNS resolvers and at most 100 destinations.
