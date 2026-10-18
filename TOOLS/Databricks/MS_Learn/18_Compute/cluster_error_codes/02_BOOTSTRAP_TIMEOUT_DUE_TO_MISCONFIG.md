---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/02_BOOTSTRAP_TIMEOUT_DUE_TO_MISCONFIG"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - BOOTSTRAP\_TIMEOUT\_DUE\_TO\_MISCONFIG

[← AZURE\_OPERATION\_NOT\_ALLOWED\_EXCEPTION + AZURE\_QUOTA\_EXCEEDED\_EXCEPTION](<01_AZURE_OPERATION_NOT_ALLOWED_EXCEPT.md>) · [CLOUD\_OPERATION\_CANCELLED →](<03_CLOUD_OPERATION_CANCELLED.md>) · section 2/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The VM bootstrap process timed out due to network connectivity issues, slow artifact downloads, or issues with the cloud provider. The bootstrap timeout is 700 seconds.

**Example error message**

```
[id: InstanceId([REDACTED]), status: INSTANCE_INITIALIZING, ...] with threshold 700 seconds timed out after 703891 milliseconds. Instance bootstrap inferred timeout reason: UnknownReason
```

**Troubleshooting steps**

1. Check connectivity to Databricks artifact storage.
2. Verify connectivity to the Databricks control plane.
3. Check DNS resolution for Databricks endpoints.
4. Verify firewall and security group rules.
5. Test whether the issue is consistent or intermittent.

**Recommended fix**

Ensure network connectivity to Databricks storage and control plane. Configure service endpoints or VPC endpoints for better network performance. Review firewall, DNS, and routing configuration. Contact Databricks support if network configuration is verified, but timeouts persist.
