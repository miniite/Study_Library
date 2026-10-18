---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/04_CLOUD_PROVIDER_RESOURCE_STOCKOUT"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT

[← CLOUD\_OPERATION\_CANCELLED](<03_CLOUD_OPERATION_CANCELLED.md>) · [CLOUD\_PROVIDER\_RESOURCE\_STOCKOUT\_DUE\_TO\_MISCONFIG →](<05_CLOUD_PROVIDER_RESOURCE_STOCKOUT_D.md>) · section 4/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure is temporarily out of capacity for the requested VM size in the selected region or zone.

**Example error message**

```
The requested VM size for resource 'Following SKUs have failed for Capacity Restrictions: Standard_DS3_v2' is currently not available in location 'westeurope'. Please try another size or deploy to a different location or different zone. See https://aka.ms/azureskunotavailable for details.
```

**Troubleshooting steps**

1. Check the [Azure Service Health dashboard](https://azure.status.microsoft/status) for known capacity issues.
2. Verify whether the issue affects specific zones or the entire region.
3. Check whether the issue is specific to your VM size.
4. Check whether the issue affects spot VMs versus on-demand VMs.

**Recommended fix**

Retry the cluster launch, try alternative VM sizes, or wait for Azure to restore capacity. Contact Azure support for the estimated capacity restoration time if the issue persists.

To reduce future stockout errors, ask your workspace admin to enable [flexible node types](<../flexible_node_types/_index.md>) so that Azure Databricks automatically falls back to compatible instance types when your preferred type is unavailable. Flexible node types are not available for GPU instance types.
