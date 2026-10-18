---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/25_NETWORK_CHECK_STORAGE_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - NETWORK\_CHECK\_STORAGE\_FAILURE

[← NETWORK\_CHECK\_NIC\_FAILURE](<24_NETWORK_CHECK_NIC_FAILURE.md>) · [NETWORK\_CONFIGURATION\_FAILURE →](<26_NETWORK_CONFIGURATION_FAILURE.md>) · section 25/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pre-bootstrap network health check failed because the VM cannot reach Azure Databricks artifact storage.

**Example error message**

```
[details] X_NHC_STORAGE_UNREACHABLE: Instance failed network health check before bootstrapping with fatal error: X_NHC_STORAGE_UNREACHABLE
2 failed component(s): internet storage
Retryable: true
```

**Troubleshooting steps**

1. Test connectivity to Azure Databricks storage endpoints from a VM in the same network.
2. Verify DNS resolution for storage URLs.
3. Check firewall, proxy, and security group or NSG rules.
4. Review whether TLS inspection devices interfere with storage connections.

**Recommended fix**

Ensure firewall rules allow access to Azure Databricks storage endpoints. Configure VPC or service endpoints where applicable. If a custom DNS server causes resolution delays or failures for storage URLs, switch to the cloud provider's default DNS or correct the DNS configuration. Contact Databricks support if storage connectivity is verified but the health check still fails.
