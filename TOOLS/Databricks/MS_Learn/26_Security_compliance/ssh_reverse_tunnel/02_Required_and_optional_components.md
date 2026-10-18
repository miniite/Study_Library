---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ssh_reverse_tunnel/02_Required_and_optional_components"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to on-premises resources using an SSH reverse tunnel - Required and optional components

[← How it works](<01_How_it_works.md>) · [Tunnel proxy hub →](<03_Tunnel_proxy_hub.md>) · section 2/5 of [Connect to on-premises resources using an SSH reverse tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Configure an SSH reverse tunnel to connect Azure Databricks classic and serverless compute to on-premises resources without opening inbound firewall access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This setup requires a dedicated network circuit between your cloud environment and your on-premises network. This circuit allows the on-premises tunnel host to initiate outbound SSH to the proxy VMs' private IP addresses. Common options include ExpressRoute or a VPN tunnel.

**Required** (minimum working setup):

- An on-premises tunnel host running `autossh` to establish the outbound SSH connection.
- One proxy VM in the cloud running `socat` to accept the tunnel and expose the resource port on its network interface.
- A network path from Azure Databricks to the proxy VM:
  - **Classic compute**: peering between the Azure Databricks VNet and the proxy hub VNet.
  - **Serverless compute**: a private endpoint connection using your cloud provider's private connectivity service and a network connectivity configuration (NCC) with a private endpoint rule.
  - **Both compute types**: configure both paths.

A single proxy VM without a load balancer is sufficient for development and testing.

**Optional** (adds high availability and production robustness):

- Additional proxy VMs for redundancy.
- A load balancer fronting the proxy VMs. Provides a stable endpoint and automatic failover when a tunnel fails.
- An HTTP health check service on each proxy VM. This allows the load balancer to detect tunnel-level failures, not only VM or port availability.

Azure Databricks recommends this configuration, but adapt it to your environment and security requirements.
