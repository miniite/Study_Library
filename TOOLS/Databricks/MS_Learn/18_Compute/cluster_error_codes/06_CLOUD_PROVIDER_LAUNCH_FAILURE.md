---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/06_CLOUD_PROVIDER_LAUNCH_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - CLOUD\_PROVIDER\_LAUNCH\_FAILURE

[← CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT\_DUE\_TO\_MISCONFIG](<05_CLOUD_PROVIDER_RESOURCE_STOCKOUT_D.md>) · [COMMUNICATION\_LOST →](<07_COMMUNICATION_LOST.md>) · section 6/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cloud provider failed to launch the requested VM instance. This is usually a cloud-provider-side issue.

**Example error message**

```
Reason: CLOUD_PROVIDER_LAUNCH_FAILURE (CLOUD_FAILURE). Parameters: databricks_error_message:The VM launch timed out. Possible causes include a full subnet, insufficient available public IPs, quota limits being exceeded, cloud provider throttling, resource conflict, or a transient issue with the cloud provider. [details] LAUNCH_TIMEOUT: timeout after 1200073 milliseconds with threshold 1200 seconds(OnDemand), instance_id:[REDACTED]
```

**Troubleshooting steps**

1. Check the `azure_error_message` in the error parameters for the specific cloud-provider failure.

1. Check the cloud provider status page for ongoing incidents in your region.
2. Review quota limits and subnet capacity if the error mentions these.

**Recommended fix**

Try again later, as most cloud provider launch failures are transient. If the issue still occurs, contact your cloud provider support with the specific detailed error from the details.

## CLUSTER\_OPERATION\_TIMEOUT

An internal cluster operation exceeded its deadline before the cluster reached the running state, so the cluster was terminated. This indicates a problem on the Azure Databricks or cloud-provider side rather than a problem with your workload. The specific cause varies and is usually transient, so this error typically clears on retry.

**Example error message**

```
Cluster '[REDACTED]' was terminated. Reason: CLUSTER_OPERATION_TIMEOUT (SERVICE_FAULT). Parameters: databricks_error_message:Instance placement request [REDACTED] exceeds deadline.
```

**Recommended fix**

Retry the job or cluster launch. If the failures persist or recur across many runs, contact Databricks support with the cluster ID and the timestamp of a failed launch.
