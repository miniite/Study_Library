---
id: "TOOLS/Databricks/MS_Learn/23_Developers/connect_on_prem_git_server"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/connect-on-prem-git-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an on-premises Git server

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/connect-on-prem-git-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect to an on-premises Git server for Databricks Serverless Private Git.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/connect-on-prem-git-server](https://learn.microsoft.com/en-us/azure/databricks/repos/connect-on-prem-git-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page provides general guidance only. Network connectivity between Azure and your on-premises environment is outside the scope of the Azure Databricks platform. You are responsible for designing and implementing connectivity that meets your security, availability, and performance requirements.

When configuring an NCC private endpoint rule for your on-premises Git server, you can't add the Git server directly to the Azure Standard Load Balancer (SLB) backend pool. IP-based backend resources must be VMs or Virtual Machine Scale Sets in the same VNet as the SLB (see [Backend pool management](https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management#limitations)).

This requires the following additional configurations:

- **Proxy server**: A VM (or Virtual Machine Scale Set for autoscaling and high availability) that forwards traffic from the SLB to your on-premises Git server.
- **Private connectivity**: A private network connection between your Azure VNet and your on-premises network.
- **DNS configuration**: DNS settings that allow the proxy server to resolve your Git server's fully qualified domain name (FQDN) to the correct IP address.

The following diagram is a high-level reference architecture of these configurations:

![On-premises configuration reference architecture diagram](<../_media/azure_ncc_private_endpoint_rule_on_prem_41f72c.png>)

## Step 1. Establish private connectivity

Work with your networking team to connect your Azure VNet to your on-premises network. Choose one of the following:

- Azure ExpressRoute (recommended for high performance and reliability)
- Site-to-site VPN (suitable for smaller or test environments)

Tip

Before continuing, confirm that traffic between the Azure VNet and your Git server’s network flows correctly.

## Step 2. Configure DNS resolution

The proxy server in Azure must resolve your Git server’s FQDN. You can configure this in the following ways:

- Custom DNS server – Use your organization’s DNS infrastructure.
- Azure Private DNS zone – Create a private DNS zone, add records for your Git server, and link the zone to your VNet.

Example using a private DNS zone:

![Example using a private DNS zone](<../_media/azure_private_dns_zone_0235fc_d82e8d.png>)

## Step 3. Deploy and configure the proxy server

- Launch a VM (or Virtual Machine Scale Set) in the same VNet as the SLB.
- Install a proxy service of your choice on the VM.

### Example using Red Hat Enterprise Linux 9.4 with HAProxy 2.4.22

Install and start HAProxy:

```bash
sudo yum update -y
sudo yum install haproxy -y
sudo vim /etc/haproxy/haproxy.cfg
sudo systemctl start haproxy
sudo systemctl status haproxy
sudo systemctl enable haproxy
```

Configuration file (/etc/haproxy/haproxy.cfg):

```text
global
    log /dev/log local0
    chroot /var/lib/haproxy
    pidfile /var/run/haproxy.pid
    maxconn 4000
    user haproxy
    group haproxy
    daemon
    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats
    # utilize system-wide crypto-policies
    ssl-default-bind-ciphers PROFILE=SYSTEM
    ssl-default-server-ciphers PROFILE=SYSTEM

defaults
    mode http
    log global
    option httplog
    option dontlognull
    option http-server-close
    option forwardfor except 127.0.0.0/8
    option redispatch
    retries 3
    timeout http-request 10s
    timeout queue 1m
    timeout connect 10s
    timeout client 1m
    timeout server 1m
    timeout http-keep-alive 10s
    timeout check 10s
    maxconn 3000

frontend main
    bind *:443
    mode tcp
    option tcplog
    default_backend git

backend git
    mode tcp
    server  onprem_git git.company.com:443 check # <-- REPLACE this with your Git server hostname/IP and port
```

Important

Do not leave `git.company.com:443` as-is. Replace it with your actual Git server’s hostname or IP and port, otherwise HAProxy can't route traffic.

After configuring the proxy, complete the following steps:

- Test connectivity from the proxy server to your on-premises Git server (for example, curl, netcat).
- Add the proxy server’s private IP to your SLB backend pool.

![Add proxy server’s private IP](<../_media/backendpool_b99ee4_e4a953.png>)

- Verify that the SLB load balancing rule reports a healthy state.

![Verify healthy state](<../_media/slbrulestatus_db652d_a3018a.png>)
