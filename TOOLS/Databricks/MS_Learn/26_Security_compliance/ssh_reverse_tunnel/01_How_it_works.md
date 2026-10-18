---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ssh_reverse_tunnel/01_How_it_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to on-premises resources using an SSH reverse tunnel - How it works

[← overview](<_index.md>) · [Required and optional components →](<02_Required_and_optional_components.md>) · section 1/5 of [Connect to on-premises resources using an SSH reverse tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Configure an SSH reverse tunnel to connect Azure Databricks classic and serverless compute to on-premises resources without opening inbound firewall access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An SSH reverse tunnel lets an on-premises tunnel host open outbound SSH connections to cloud proxy VMs in Azure. Azure Databricks connects to the proxy VMs through a load balancer, and traffic flows back through the tunnel to the on-premises resource. The on-premises network requires only outbound SSH (port 22) to Azure, so no incoming ports are required.

In a reverse tunnel, the on-premises host initiates the connection outbound (on-premises to cloud) to avoid relaxing firewall restrictions, and the return traffic flows back (cloud to on-premises) over the established path.

Classic compute reaches the proxy VMs through peering. Serverless compute reaches them through a private endpoint connection using your cloud provider's private connectivity service.

Note

This is a self-managed solution. You provision and maintain the proxy VMs and the on-premises tunnel host.
