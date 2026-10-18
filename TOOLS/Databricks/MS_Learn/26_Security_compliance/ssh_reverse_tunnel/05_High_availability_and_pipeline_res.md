---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ssh_reverse_tunnel/05_High_availability_and_pipeline_res"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to on-premises resources using an SSH reverse tunnel - High availability and pipeline resilience

[← Configure Azure Databricks](<04_Configure_Azure_Databricks.md>) · [overview ↑](<_index.md>) · section 5/5 of [Connect to on-premises resources using an SSH reverse tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Configure an SSH reverse tunnel to connect Azure Databricks classic and serverless compute to on-premises resources without opening inbound firewall access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With two or more proxy VMs in the backend pool, a tunnel failure on a single instance does not interrupt service. If a tunnel fails, the health check service returns HTTP 503. The load balancer then stops routing new connections to that VM within approximately 10 seconds.

Note

Use the load balancer frontend IP in your connection string, not the IP of an individual proxy VM. If a tunnel drops, the load balancer automatically reroutes traffic without manual intervention or pipeline downtime.

| Failure scenario | Without application health check | With application health check |
| --- | --- | --- |
| Proxy VM stops responding | Load balancer detects → failover | Load balancer detects → failover |
| Port forwarder stops | Load balancer detects → failover | Load balancer detects → failover |
| SSH tunnel fails, port forwarder running | Load balancer can't detect → intermittent failures | Load balancer detects (HTTP 503) → failover |

For Lakeflow Connect CDC pipelines, set binary log retention to at least 7 days. If the CDC gateway is offline when the binary logs expire, the pipeline must perform a full re-snapshot of all source tables.

## Known limitations

This solution has the following limitations.

- Each on-premises resource requires a distinct port mapping on each proxy VM. For multiple resources of the same type on the same default port, use different ports on the proxy VM's network interface (for example, 3306, 3307, or 3308) or use separate proxy VMs.
- You must provision and maintain the proxy VMs and the on-premises tunnel host.
- A load balancer blocks default outbound internet connectivity for VMs in the backend pool. Install required packages before adding VMs to the pool.
- The **Test Connection** button in the Azure Databricks UI does not work for private endpoint connections.
- In Shared access mode, Maven JDBC libraries are only available on the driver node. Use Single User access mode for JDBC workloads.

## Next steps

- [Configure private connectivity to Azure resources](<../serverless_private_link/_index.md>)
- [Azure Databricks Reverse SSH Tunnel for On-Premises Connectivity](https://community.databricks.com/t5/technical-blog/azure-databricks-reverse-ssh-tunnel-for-on-premises-connectivity/ba-p/155969)
