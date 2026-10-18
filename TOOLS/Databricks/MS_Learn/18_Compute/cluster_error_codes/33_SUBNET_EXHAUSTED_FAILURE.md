---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/33_SUBNET_EXHAUSTED_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - SUBNET\_EXHAUSTED\_FAILURE

[← STORAGE\_DOWNLOAD\_FAILURE\_SLOW](<32_STORAGE_DOWNLOAD_FAILURE_SLOW.md>) · [overview ↑](<_index.md>) · section 33/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 33/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure subnet has run out of available IP addresses. Each Azure Databricks instance requires one IP address in both the private and public subnets.

**Example error message**

```
Subnet /subscriptions/[REDACTED]/resourceGroups/[REDACTED]/providers/Microsoft.Network/virtualNetworks/VNET_DATA01_DEV/subnets/SN_DATABRICKS_CORE_PUBLIC with address prefix [REDACTED]/26 does not have enough capacity for 1 IP addresses.
```

**Troubleshooting steps**

1. Check the subnet CIDR range and available addresses in Azure Portal.
2. Review the number of network interfaces in the subnet.
3. Verify subnet configuration for the Azure Databricks workspace.
4. Calculate IP requirements: (number of nodes) × (2 subnets) = total IPs needed.

**Recommended fix**

Use fewer, larger instances to reduce IP consumption, clean up unused resources in the subnet, or create a new workspace with larger subnet CIDR ranges. See [Update workspace network configuration](<../../26_Security_compliance/update_workspaces.md>) for more information on updating workspace subnet configuration. If changing subnet configuration is not possible, contact Databricks support for workspace migration assistance.

## WORKSPACE\_CANCELLED\_ERROR

The cluster launch failed because the workspace was cancelled while the cluster was being provisioned.

**Example error message**

```
Workspace Cancelled Error
```

**Troubleshooting steps**

1. Check whether the workspace was cancelled or deleted during cluster launch.
2. Review workspace status in the account console.
3. Identify whether cluster upsize requests were in progress when the workspace was cancelled.

**Recommended fix**

Create a new workspace. Contact Databricks support if the workspace appears active but clusters still terminate with this error.

## WORKSPACE\_CONFIGURATION\_ERROR

Workspace-level misconfiguration is preventing cluster launch, including issues with IAM roles or service principal permissions.

**Troubleshooting steps**

1. Review recent changes to workspace configuration.
2. Check the cloud provider console for policy or permission changes.

1. Verify service principal permissions on all required resource groups.

**Recommended fix**

Verify that the service principal has the required permissions across all resource groups. Review workspace security configuration.

Contact Databricks support if the workspace configuration appears correct or if the cross-account role setup needs verification.
