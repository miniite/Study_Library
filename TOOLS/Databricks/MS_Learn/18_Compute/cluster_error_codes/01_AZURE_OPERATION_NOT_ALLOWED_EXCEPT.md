---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/01_AZURE_OPERATION_NOT_ALLOWED_EXCEPT"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - AZURE\_OPERATION\_NOT\_ALLOWED\_EXCEPTION + AZURE\_QUOTA\_EXCEEDED\_EXCEPTION

[← overview](<_index.md>) · [BOOTSTRAP\_TIMEOUT\_DUE\_TO\_MISCONFIG →](<02_BOOTSTRAP_TIMEOUT_DUE_TO_MISCONFIG.md>) · section 1/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## AZURE\_OPERATION\_NOT\_ALLOWED\_EXCEPTION

An Azure operation failed due to permission restrictions, policy violations, or account limitations.

**Example error message**

```
Encountered error while client authentication.
```

**Troubleshooting steps**

1. Review Azure activity logs for detailed error information.
2. Check service principal permissions on the resource group.
3. Verify that Azure policies are not blocking the operation.
4. Check subscription state and status.
5. Review recent changes to permissions or policies.

**Recommended fix**

Grant the required permissions to the service principal, update Azure policies if they are blocking operations, verify that the subscription is active, or resolve any account restrictions. Contact Azure support for assistance with permission configuration.

The cluster launch would exceed the Azure subscription quota limits for the requested VM family.

**Example error message**

```
Operation could not be completed as it results in exceeding approved standardDSv2Family Cores quota. Additional details - Deployment Model: Resource Manager, Location: westeurope, Current Limit: 350, Current Usage: 344, Additional Required: 8, (Minimum) New Limit Required: 352.
```

**Troubleshooting steps**

1. Check current quota usage in Azure Portal under **Subscriptions > Usage + quotas**.
2. Identify which VM family quota is exceeded.
3. Review all running VMs and clusters in the subscription.
4. Check whether recent cluster launches have increased usage.

**Recommended fix**

[Request a quota increase](https://learn.microsoft.com/en-us/azure/quotas/per-vm-quota-requests) through Azure Portal, terminate unused clusters to free quota, or use different VM types with available quota. Contact Azure support for quota increase assistance.
