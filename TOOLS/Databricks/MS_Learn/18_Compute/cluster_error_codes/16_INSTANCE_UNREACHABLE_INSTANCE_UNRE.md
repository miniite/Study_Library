---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/16_INSTANCE_UNREACHABLE_INSTANCE_UNRE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - INSTANCE\_UNREACHABLE / INSTANCE\_UNREACHABLE\_DUE\_TO\_MISCONFIG

[← INIT\_SCRIPT\_FAILURE](<15_INIT_SCRIPT_FAILURE.md>) · [INVALID\_ARGUMENT →](<17_INVALID_ARGUMENT.md>) · section 16/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instances are unreachable due to network misconfiguration, firewall rules, or connectivity issues. Both error codes share the same underlying failure and troubleshooting guidance. `INSTANCE_UNREACHABLE_DUE_TO_MISCONFIG` is typically reported when the workspace has a history of similar connectivity failures.

**Example error message**

```
Bootstrap completes in the VM but control plane failed to reach the node. Please review your network configuration or firewall settings to allow Databricks to reach the node.
```

**Troubleshooting steps**

1. Review firewall rules and network security settings for required inbound ports.
2. Test connectivity from the control plane to the instance network.
3. Check for asymmetric routing issues.
4. Review firewall logs for dropped connections.
5. Verify that instances have the correct security group assignments.

For Azure, also check NSG inbound rules on Azure Databricks subnets and verify that UDR route tables are correctly configured.

**Recommended fix**

Ensure security groups or NSGs allow required inbound traffic from the Azure Databricks control plane. Verify that route tables enable bidirectional communication. Contact Databricks support for assistance with network connectivity troubleshooting.
