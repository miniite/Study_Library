---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/32_STORAGE_DOWNLOAD_FAILURE_SLOW"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - STORAGE\_DOWNLOAD\_FAILURE\_SLOW

[← SPARK\_STARTUP\_FAILURE](<31_SPARK_STARTUP_FAILURE.md>) · [SUBNET\_EXHAUSTED\_FAILURE →](<33_SUBNET_EXHAUSTED_FAILURE.md>) · section 32/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 32/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Downloading artifacts from Azure Databricks storage is failing or too slow due to network connectivity, firewall, or DNS issues.

**Example error message**

```
Instance bootstrap failed command: Command_UpdateWorker
Failure message: Trying DNS probe for: https://[REDACTED].blob.core.windows.net/update/worker-artifacts/...
```

**Troubleshooting steps**

1. Check firewall rules for Azure Databricks storage endpoints.
2. Verify DNS resolution for storage URLs.
3. Test download speed from a VM in the same network.
4. Review network bandwidth utilization.
5. Check for proxy or network inspection devices.
6. Verify routes to storage endpoints.

**Recommended fix**

Ensure firewall rules allow access to Azure Databricks storage endpoints.

Configure service endpoints for Azure Storage in your VNet.

Review and optimize network inspection devices if present. Contact Databricks support if connectivity to storage endpoints is verified but downloads still fail.

## STORAGE\_DOWNLOAD\_FAILURE\_THROTTLED

Artifact downloads during bootstrap are being throttled by the cloud storage provider due to elevated load or egress limits.

**Example error message**

```
Worker artifact download servers are seeing elevated load and throttling requests.
```

**Troubleshooting steps**

1. Review cluster event logs for storage-specific throttling errors (for example, HTTP 503 or `ServerBusy`).

**Recommended fix**

Retry the cluster launch after a short delay. Contact Databricks support if the issue persists across multiple retry attempts.
