---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/23_NETWORK_CHECK_MULTIPLE_COMPONENTS"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE / NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE\_DUE\_TO\_MISCONFIG

[← NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE / NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE\_DUE\_TO\_MISCONFIG](<22_NETWORK_CHECK_METADATA_ENDPOINT_FA.md>) · [NETWORK\_CHECK\_NIC\_FAILURE →](<24_NETWORK_CHECK_NIC_FAILURE.md>) · section 23/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pre-bootstrap network health check failed across multiple network components such as the control plane, storage, DNS, or internet connectivity. Both error codes share the same underlying failure and troubleshooting guidance. `NETWORK_CHECK_MULTIPLE_COMPONENTS_FAILURE_DUE_TO_MISCONFIG` is typically reported when the workspace has a history of similar network health check failures.

The `failed component(s)` line in the error message lists the specific components that failed. Use the following table to find the dedicated troubleshooting section for each component. When multiple components fail together, the root cause is usually shared (for example, a DNS or firewall change).

| Component in message | Meaning | Troubleshooting section |
| --- | --- | --- |
| `nic` | VM network interface (down or missing route) | [NETWORK\_CHECK\_NIC\_FAILURE](#network-check-nic-failure) |
| `dns_server` | Configured DNS server unreachable | [NETWORK\_CHECK\_DNS\_SERVER\_FAILURE](#network-check-dns-server-failure) |
| `metadata_endpoint` | Cloud instance metadata service (`169.254.169.254`) | [NETWORK\_CHECK\_METADATA\_ENDPOINT\_FAILURE](#network-check-metadata-endpoint-failure) |
| `storage` | Azure Databricks artifact storage | [NETWORK\_CHECK\_STORAGE\_FAILURE](#network-check-storage-failure) |
| `control_plane` | Azure Databricks control plane | [NETWORK\_CHECK\_CONTROL\_PLANE\_FAILURE](#network-check-control-plane-failure) |
| `internet` | General outbound internet connectivity | Not a standalone code; use it as a signal of a broad egress or DNS problem affecting the components above. |

**Example error message**

```
Instance failed network health check before bootstrapping with fatal error: X_NHC_MULTIPLE_COMPONENTS_FAILURE
3 failed component(s): control_plane internet storage
Retryable: false
```

**Troubleshooting steps**

1. Review cluster event logs to identify which components failed the health check.
2. Test connectivity to control plane, storage, and DNS endpoints from a VM in the same network.
3. Check for broad network outages or firewall changes.
4. Verify whether the issue is transient or persistent.
5. Review recent changes to firewall, DNS, proxy, or routing configuration.
6. Check whether a customer-managed VPC or VNet injection configuration blocks required traffic.

**Recommended fix**

Address the underlying network connectivity issues for all failed components. Review firewall, DNS, and routing configuration holistically. Correct network misconfiguration affecting multiple endpoints and ensure settings allow access to the Azure Databricks control plane and artifact storage. Retry the cluster launch after network issues are resolved. Contact Databricks support if multiple components fail despite verified network configuration.
