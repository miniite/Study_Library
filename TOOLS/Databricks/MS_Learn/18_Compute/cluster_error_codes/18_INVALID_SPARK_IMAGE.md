---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/18_INVALID_SPARK_IMAGE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - INVALID\_SPARK\_IMAGE

[← INVALID\_ARGUMENT](<17_INVALID_ARGUMENT.md>) · [INVALID\_WORKER\_ENVIRONMENT →](<19_INVALID_WORKER_ENVIRONMENT.md>) · section 18/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A cluster node could not set up the Spark container because the Databricks Runtime image could not be retrieved during startup, so the cluster failed to launch. This points to a problem on the Azure Databricks side rather than your cluster configuration. The most common cause is that the runtime image was not available in your region's artifact storage, so nodes could not download it.

This error indicates that the requested runtime version is valid. If it were an unknown or mistyped Databricks Runtime version, it would be rejected up front with an `INVALID_PARAMETER_VALUE` API error during cluster creation, so it would never reach launch. A version that has reached end of support instead surfaces as [EOS\_SPARK\_IMAGE](#eos-spark-image).

**Example error message**

```
Cluster '[REDACTED]' was terminated. Reason: INVALID_SPARK_IMAGE (SERVICE_FAULT). Parameters: databricks_error_message:Spark image [REDACTED] does not exist.
```

**Recommended fix**

Retry the cluster launch. If the failure persists, contact Databricks support with the cluster ID, the Databricks Runtime version, and the timestamp of a failed launch, so the runtime image can be republished to your region.
