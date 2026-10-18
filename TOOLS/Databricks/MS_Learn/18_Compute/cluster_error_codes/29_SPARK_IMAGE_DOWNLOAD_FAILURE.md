---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/29_SPARK_IMAGE_DOWNLOAD_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - SPARK\_IMAGE\_DOWNLOAD\_FAILURE

[← RATE\_LIMITED](<28_RATE_LIMITED.md>) · [SPARK\_IMAGE\_NOT\_FOUND →](<30_SPARK_IMAGE_NOT_FOUND.md>) · section 29/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 29/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cluster failed to download the Spark container image from Azure Databricks artifact storage during bootstrap.

**Example error message**

```
Failed to set up spark container due to an image download failure: Exception when downloading spark image:
```

**Troubleshooting steps**

1. Check connectivity to Azure Databricks artifact storage from the compute plane network.
2. Verify DNS resolution for storage endpoints.
3. Review firewall, proxy, and security group or NSG rules.
4. Check whether the issue affects multiple clusters or a single cluster.

**Recommended fix**

Ensure network connectivity to Azure Databricks storage endpoints. Configure VPC or service endpoints where applicable to improve download reliability. Retry the cluster launch. Contact Databricks support if connectivity is verified but downloads still fail.
