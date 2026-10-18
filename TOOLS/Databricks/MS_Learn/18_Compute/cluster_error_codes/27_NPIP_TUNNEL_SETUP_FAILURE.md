---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/27_NPIP_TUNNEL_SETUP_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NPIP\_TUNNEL\_SETUP\_FAILURE

[← NETWORK\_CONFIGURATION\_FAILURE](<26_NETWORK_CONFIGURATION_FAILURE.md>) · [RATE\_LIMITED →](<28_RATE_LIMITED.md>) · section 27/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The bootstrap script failed to set up the NPIP tunnel connection within the timeout. This occurs after the cloud provider launches the instance and the bootstrap script attempts to establish the SCC relay tunnel.

**Example error message**

```
Cluster '[REDACTED]' was terminated. Reason: NPIP_TUNNEL_SETUP_FAILURE (SERVICE_FAULT). Parameters: databricks_error_message:VM setup failed due to Ngrok setup timeout. [details] NPIP_TUNNEL_SETUP_FAILURE: Instance bootstrap failed command: WaitForNgrokTunnel Failure message: Timed out waiting for ngrok tunnel to be up(OnDemand), instance_id:[REDACTED]
```

**Troubleshooting steps**

1. Check the network configuration between the SCC relay and the Azure Databricks compute plane subnets.
2. Review firewall and proxy settings that might block tunnel setup on port 443 or 6666.

**Recommended fix**

Ensure network connectivity from the compute plane to the SCC relay endpoint. Launch an instance in the Azure Databricks compute plane VPC/VNet and check connectivity to the SCC relay:

```
nslookup <SCC relay fqdn>
nc -vz <SCC relay fqdn> 443
```

If there is a firewall or proxy, verify it allows traffic to the relay on the required ports. Consult the public network configuration docs and ensure you have the right egress rules set up and can connect to SCC endpoint from your VPC/VNet. If the issue occurs even though there is no problem in your network configuration, contact Databricks support.
