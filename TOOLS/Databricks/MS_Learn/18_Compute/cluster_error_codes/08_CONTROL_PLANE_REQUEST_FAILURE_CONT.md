---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/08_CONTROL_PLANE_REQUEST_FAILURE_CONT"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - CONTROL\_PLANE\_REQUEST\_FAILURE / CONTROL\_PLANE\_REQUEST\_FAILURE\_DUE\_TO\_MISCONFIG

[← COMMUNICATION\_LOST](<07_COMMUNICATION_LOST.md>) · [DOCKER\_CONTAINER\_CREATION\_EXCEPTION →](<09_DOCKER_CONTAINER_CREATION_EXCEPTIO.md>) · section 8/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The VM bootstrap process failed because the instance could not reach the Azure Databricks control plane to retrieve bootstrap steps. Both error codes share the same underlying failure and troubleshooting guidance. `CONTROL_PLANE_REQUEST_FAILURE_DUE_TO_MISCONFIG` is typically reported when the workspace has a history of similar control plane connectivity failures.

**Example error messages**

```
Failed to get instance bootstrap steps from the Databricks Control Plane. Please check that instances have connectivity to the Databricks Control Plane.
```

```
Network health check reported that instance is unable to reach Databricks Control Plane. Please check that instances have connectivity to the Databricks Control Plane. Instance bootstrap inferred timeout reason: NetworkHealthCheck_CP_Failed
```

**Troubleshooting steps**

1. Decode any Base64-encoded error messages in the cluster event log.
2. Check DNS settings in your network configuration.
3. Review firewall rules and network security settings.
4. Test control plane connectivity from a VM in the same network.
5. Verify custom DNS servers are functional and reachable.

For Azure environments, also check UDR (User-Defined Routes) configuration and NSG rules on Azure Databricks subnets.

**Recommended fix**

Verify DNS server configuration and reachability. Ensure firewall rules allow outbound traffic to the Azure Databricks control plane.

If using UDR with a firewall, ensure Azure Databricks service tags route to the internet. Test with Azure DNS (`168.63.129.16`) temporarily to isolate DNS issues.

Contact Databricks support if the network configuration appears correct, but the issue persists.
