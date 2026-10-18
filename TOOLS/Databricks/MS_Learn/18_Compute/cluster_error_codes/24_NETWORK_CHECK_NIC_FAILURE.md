---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/24_NETWORK_CHECK_NIC_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NETWORK\_CHECK\_NIC\_FAILURE

[← NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE / NETWORK\_CHECK\_MULTIPLE\_COMPONENTS\_FAILURE\_DUE\_TO\_MISCONFIG](<23_NETWORK_CHECK_MULTIPLE_COMPONENTS.md>) · [NETWORK\_CHECK\_STORAGE\_FAILURE →](<25_NETWORK_CHECK_STORAGE_FAILURE.md>) · section 24/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pre-bootstrap network health check detected a network interface card (NIC) issue such as the interface being down or missing required routes.

**Example error message**

```
Instance failed network health check before bootstrapping with fatal error: X_NHC_NIC_STATE_DOWN
1 failed component(s): nic
Retryable: true
```

**Troubleshooting steps**

1. Review cluster event logs for NIC state or routing errors.
2. Verify subnet and route table configuration.
3. Review VM OS logs and metrics for NIC or host-level networking issues on cloud provider console.
4. Confirm that the VM was provisioned with no error on cloud provider console.
5. Check for cloud provider networking incidents in the region.

**Recommended fix**

Retry the cluster launch, as NIC issues are often transient. If the issue persists, review network configuration with your cloud provider or network administrator. Contact Databricks support if failures continue across multiple retry attempts.
