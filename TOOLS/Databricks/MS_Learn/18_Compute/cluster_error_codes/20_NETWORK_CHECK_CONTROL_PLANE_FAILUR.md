---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/20_NETWORK_CHECK_CONTROL_PLANE_FAILUR"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NETWORK\_CHECK\_CONTROL\_PLANE\_FAILURE / NETWORK\_CHECK\_CONTROL\_PLANE\_FAILURE\_DUE\_TO\_MISCONFIG

[← INVALID\_WORKER\_ENVIRONMENT](<19_INVALID_WORKER_ENVIRONMENT.md>) · [NETWORK\_CHECK\_DNS\_SERVER\_FAILURE / NETWORK\_CHECK\_DNS\_SERVER\_FAILURE\_DUE\_TO\_MISCONFIG →](<21_NETWORK_CHECK_DNS_SERVER_FAILURE_N.md>) · section 20/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pre-bootstrap network health check failed when attempting to reach the Azure Databricks control plane. Both error codes share the same underlying failure and troubleshooting guidance. `NETWORK_CHECK_CONTROL_PLANE_FAILURE_DUE_TO_MISCONFIG` is typically reported when the workspace has a history of similar network health check failures.

**Example error message**

```
Instance failed network health check before bootstrapping with fatal error: X_NHC_CONTROL_PLANE_UNREACHABLE
1 failed component(s): control_plane
Retryable: true
```

**Troubleshooting steps**

1. Review cluster event logs for specific connection failure details.
2. Test control plane connectivity from a VM in the same network.
3. Check DNS resolution for Azure Databricks control plane endpoints.
4. Check whether a firewall is intercepting or blocking traffic.
5. Verify firewall rules and route tables allow outbound HTTPS traffic.

For Azure, also check NSG outbound rules on Azure Databricks subnets and verify UDR configuration. If using a firewall, ensure Azure Databricks service tags route to the internet.

**Recommended fix**

Verify that security group or NSG rules allow outbound traffic to the Azure Databricks control plane. Correct DNS, firewall, and routing configuration as needed. If using UDR with a firewall, ensure Azure Databricks service tags route to the internet. Contact Databricks support if network configuration is verified correct but the health check still fails.
