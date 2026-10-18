---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/30_SPARK_IMAGE_NOT_FOUND"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - SPARK\_IMAGE\_NOT\_FOUND

[← SPARK\_IMAGE\_DOWNLOAD\_FAILURE](<29_SPARK_IMAGE_DOWNLOAD_FAILURE.md>) · [SPARK\_STARTUP\_FAILURE →](<31_SPARK_STARTUP_FAILURE.md>) · section 30/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The specified Spark image does not exist in Azure Databricks artifact storage.

**Example error message**

```
Failed to set up the Spark container on instance [REDACTED] could not find internal Spark image snapshot__17.x-snapshot-scala2.13__databricks__17.4.0_
```

**Troubleshooting steps**

1. Verify the Databricks Runtime version configured on the cluster.
2. Check whether a custom Spark image name or tag is specified.
3. Confirm the runtime version is supported in your workspace region.
4. Review recent changes to cluster or job configuration.

**Recommended fix**

Select a supported Databricks Runtime version or verify the custom Spark image exists. Update the cluster configuration to use a valid runtime version and retry the launch. Contact Databricks support if the runtime version should be available but the image cannot be found.
