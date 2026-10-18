---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/21_NETWORK_CHECK_DNS_SERVER_FAILURE_N"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NETWORK\_CHECK\_DNS\_SERVER\_FAILURE / NETWORK\_CHECK\_DNS\_SERVER\_FAILURE\_DUE\_TO\_MISCONFIG

[← NETWORK\_CHECK\_CONTROL\_PLANE\_FAILURE / NETWORK\_CHECK\_CONTROL\_PLANE\_FAILURE\_DUE\_TO\_MISCONFIG](<20_NETWORK_CHECK_CONTROL_PLANE_FAILUR.md>) · [NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE / NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE\_DUE\_TO\_MISCONFIG →](<22_NETWORK_CHECK_METADATA_ENDPOINT_FA.md>) · section 21/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pre-bootstrap network health check failed because the VM cannot reach the configured DNS server. Both error codes share the same underlying failure and troubleshooting guidance. `NETWORK_CHECK_DNS_SERVER_FAILURE_DUE_TO_MISCONFIG` is typically reported when the workspace has a history of similar network health check failures.

**Example error message**

```
[details] X_NHC_DNS_SERVER_UNREACHABLE: Instance failed network health check before bootstrapping with fatal error: X_NHC_DNS_SERVER_UNREACHABLE
4 failed component(s): control_plane dns_server internet storage
Retryable: true
```

**Troubleshooting steps**

1. Verify DNS server IP addresses configured for the subnet or VNet.
2. Test DNS server reachability from a VM in the same network.
3. Check firewall rules that may block DNS traffic on port 53.
4. Review custom DNS server configuration, forwarders, and conditional forwarding rules.
5. Test DNS resolution for Azure Databricks control plane and storage endpoints from a VM in the same network.
6. Check for typos or unreachable DNS server IP addresses in network configuration.

**Recommended fix**

Ensure DNS servers are reachable and functional from the compute plane network. Update firewall or NSG rules to allow DNS traffic. If a custom DNS server is unreachable or misconfigured, consider switching to the cloud provider's default DNS. Correct DNS server configuration and ensure compute instances can resolve Azure Databricks endpoints. Contact Databricks support if DNS configuration is verified but lookups still fail.
