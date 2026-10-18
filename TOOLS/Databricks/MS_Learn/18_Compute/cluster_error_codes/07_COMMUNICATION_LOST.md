---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/07_COMMUNICATION_LOST"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - COMMUNICATION\_LOST

[← CLOUD\_PROVIDER\_LAUNCH\_FAILURE](<06_CLOUD_PROVIDER_LAUNCH_FAILURE.md>) · [CONTROL\_PLANE\_REQUEST\_FAILURE / CONTROL\_PLANE\_REQUEST\_FAILURE\_DUE\_TO\_MISCONFIG →](<08_CONTROL_PLANE_REQUEST_FAILURE_CONT.md>) · section 7/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cluster was terminated because the control plane lost communication with the instance. This may be caused by unexpected instance state, instance termination, or network-level issues where the control plane cannot ping the instance for a prolonged period.

**Example error message**

```
Cluster '[REDACTED]' was terminated. Reason: COMMUNICATION_LOST (CLOUD_FAILURE). Parameters: instance_id:[REDACTED], databricks_error_message:Node health check failed.
```

**Troubleshooting steps**

1. Check the network configuration between the Azure Databricks compute plane and the SCC relay endpoint. If there is a firewall or proxy between them, it might block the health check communication. Consult with your network administrator.
2. Check CPU and memory usage of the node on cluster metrics. If resources are exhausted, the instance may not respond to the health check. Consider using a bigger instance type.
3. Check with your cloud provider if the instance was terminated or impaired externally (for example, AWS instance retirement, Azure host maintenance).
4. Review Spark driver and executor logs for errors that may have caused the instance to become unresponsive (for example, OOM or long GC pauses).

**Recommended fix**

Review firewall and proxy settings with your network administrator. If the error was caused by the cloud provider terminating the instance, try again later. If it was caused by resource exhaustion, consider upgrading to a larger instance type. If the issue persists, contact Databricks support.
