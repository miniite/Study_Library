---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/05_CLOUD_PROVIDER_RESOURCE_STOCKOUT_D"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT\_DUE\_TO\_MISCONFIG

[← CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT](<04_CLOUD_PROVIDER_RESOURCE_STOCKOUT.md>) · [CLOUD\_PROVIDER\_LAUNCH\_FAILURE →](<06_CLOUD_PROVIDER_LAUNCH_FAILURE.md>) · section 5/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cloud provider could not allocate the requested VM resources due to cluster configuration constraints such as instance type, availability zone, or placement settings.

**Example error message**

```
The VM launch failed due to restrictive constraint. To reduce future stockout errors, enable flexible node types if not already enabled so Databricks can automatically fall back to alternative instance types.
```

**Troubleshooting steps**

1. Review the cluster instance type and availability zone configuration.
2. Check whether flexible node types or automatic fallback is enabled.
3. Verify that the requested instance type is available in the selected zone.
4. Review cluster event logs for constraint or placement details.

**Recommended fix**

Enable [flexible node types](<../flexible_node_types/_index.md>), try a different availability zone, or select alternative instance types. Update compute policies or instance type allowlists to include fallback options. Contact Databricks support if configuration changes do not resolve the stockout.
