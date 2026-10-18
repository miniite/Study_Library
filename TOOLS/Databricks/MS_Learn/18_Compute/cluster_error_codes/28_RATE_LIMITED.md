---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/28_RATE_LIMITED"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - RATE\_LIMITED

[← NPIP\_TUNNEL\_SETUP\_FAILURE](<27_NPIP_TUNNEL_SETUP_FAILURE.md>) · [SPARK\_IMAGE\_DOWNLOAD\_FAILURE →](<29_SPARK_IMAGE_DOWNLOAD_FAILURE.md>) · section 28/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The cluster launch was rate limited because the workspace exceeded its capacity or request limits.

**Example error message**

```
Your workspace upsize request timed out because it exceeded the workspace-level capacity limit.
```

**Troubleshooting steps**

1. Check whether multiple clusters or jobs are launching simultaneously.
2. Review concurrent cluster and job activity in the workspace.
3. Identify whether the failure occurs during peak usage periods.
4. Check cluster event logs for workspace-level throttling messages.

**Recommended fix**

Reduce concurrent cluster launches, stagger job schedules, or wait before retrying. Request a workspace capacity limit increase through Databricks support if your workload consistently requires higher concurrency. Retry the cluster launch after throttling subsides.

## REQUEST\_THROTTLED

API requests to the cloud provider are being throttled due to rate limiting.

**Example error message**

```
TEMPORARILY_UNAVAILABLE: Too many requests from workspace [REDACTED]
```

**Troubleshooting steps**

1. Check whether multiple clusters are launching simultaneously.
2. Review API request rate limits for your account.
3. Identify whether other services are making concurrent API calls.
4. Check for automated systems making frequent requests.

**Recommended fix**

Reduce concurrent cluster launches, request an API rate limit increase from your cloud provider, implement exponential backoff in automation scripts, or stagger cluster launch times.

## SPOT\_INSTANCE\_TERMINATION

Spot or preemptible instances were terminated by the cloud provider due to capacity needs or pricing changes.

**Example error message**

```
Server.SpotInstanceTermination: Spot instance termination
```

**Troubleshooting steps**

1. Check the cluster event logs for the termination timestamp.
2. Review spot pricing history in your region.
3. Identify whether terminations occur at specific times.
4. Check whether multiple instances were terminated simultaneously.

**Recommended fix**

Switch to on-demand instances for production workloads, implement job retry logic to handle interruptions, or use a mix of on-demand and spot instances. Spot instances are best for fault-tolerant workloads.
