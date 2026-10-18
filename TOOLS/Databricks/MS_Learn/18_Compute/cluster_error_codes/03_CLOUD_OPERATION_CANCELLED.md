---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/03_CLOUD_OPERATION_CANCELLED"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - CLOUD\_OPERATION\_CANCELLED

[← BOOTSTRAP\_TIMEOUT\_DUE\_TO\_MISCONFIG](<02_BOOTSTRAP_TIMEOUT_DUE_TO_MISCONFIG.md>) · [CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT →](<04_CLOUD_PROVIDER_RESOURCE_STOCKOUT.md>) · section 3/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cluster was terminated because an underlying cloud provider operation was cancelled before the instance launch completed.

**Example error message**

```
Cluster terminated because an underlying cloud operation was cancelled. GCP Error: GCE Operation failed: Operation was canceled by user ''.
```

**Troubleshooting steps**

1. Check cluster event logs for cloud provider error codes and messages.
2. Review whether a concurrent operation or automation cancelled the cloud resource.
3. Check cloud provider activity logs for cancelled operations.
4. Verify whether the issue is transient or reproducible.

**Recommended fix**

Retry the cluster launch. If the cancellation was caused by external automation or manual intervention, resolve the conflicting operation before retrying. Contact your cloud provider support first if the issue persists without an identifiable cause. Contact Databricks support if the cloud provider cannot identify the cause.
