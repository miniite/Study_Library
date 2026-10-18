---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ssh_reverse_tunnel/03_Tunnel_proxy_hub"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to on-premises resources using an SSH reverse tunnel - Tunnel proxy hub

[← Required and optional components](<02_Required_and_optional_components.md>) · [Configure Azure Databricks →](<04_Configure_Azure_Databricks.md>) · section 3/5 of [Connect to on-premises resources using an SSH reverse tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Configure an SSH reverse tunnel to connect Azure Databricks classic and serverless compute to on-premises resources without opening inbound firewall access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The proxy hub consists of the following components.

- **Proxy VMs** (at least two for high availability). Each proxy VM runs three services:
  - **sshd**: The SSH daemon accepts incoming reverse tunnels from the on-premises tunnel host and places the tunnel listener on `localhost` (for example, `localhost:13306` for MySQL).
  - **socat**: Bridges the VM's network interface to the tunnel listener (for example, `NIC:3306 → localhost:13306`), so traffic from Azure Databricks can reach the tunnel endpoint.
  - **HTTP health check service**: Returns HTTP 200 when the tunnel is active and HTTP 503 when it is not. A plain TCP probe only detects whether socat is listening; an application-level HTTP probe detects a dead tunnel even when socat is still running.
- **Load balancer**:
  - **Frontend**: Private IP in the proxy subnet.
  - **Backend pool**: All proxy VMs.
  - **Load balancing rule**: TCP on the resource port (for example, port 3306 for MySQL).
  - **Health probe**: HTTP GET against the health check endpoint on each proxy VM. A recommended starting point is a 5-second interval with 2 consecutive failures to mark a VM unhealthy — tune to your recovery tolerance.
- **Private connectivity service** (required for serverless compute): Attached to the load balancer frontend with a dedicated NAT subnet. Azure uses a Private Link Service (PLS).
- **On-premises tunnel host**: Runs one `autossh` process per proxy VM. A single `autossh` connection supports multiple `-R` port forwards (one SSH connection, multiple tunnels) for multi-resource setups. Use systemd services with `Restart=always`. Interactive tunnels terminate at logoff and are not suitable for production.
