---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/15_INIT_SCRIPT_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - INIT\_SCRIPT\_FAILURE

[← HIVEMETASTORE\_CONNECTIVITY\_FAILURE](<14_HIVEMETASTORE_CONNECTIVITY_FAILURE.md>) · [INSTANCE\_UNREACHABLE / INSTANCE\_UNREACHABLE\_DUE\_TO\_MISCONFIG →](<16_INSTANCE_UNREACHABLE_INSTANCE_UNRE.md>) · section 15/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A [cluster-scoped init script](<../cluster_scoped.md>) failed during startup, preventing the cluster from launching. Init scripts run on the driver and every worker node, so a failure on any node can terminate the cluster. There are two failure modes:

- The script could not be loaded from its configured location.
- The script loaded but failed while running, returning a non-zero exit status.

The error message names the failing script's path and includes the underlying error. A failure in a [global init script](<../global.md>) instead surfaces as [GLOBAL\_INIT\_SCRIPT\_FAILURE](#global-init-script-failure).

**Example error message**

```
Cluster scoped init script /Volumes/[REDACTED]/init.sh failed: Script exit status is non-zero
```

**Troubleshooting steps**

For either failure mode, start by reviewing the init script logs to identify the cause:

1. On the failed compute details page, click the **Configuration** tab. Click the **Advanced** toggle, then the **Logging** tab. Note the cluster log delivery destination and **Log path** (or see both in the API's `cluster_log_conf` object).
2. If log delivery was not enabled for the failed launch, edit the compute configuration:

   - For all-purpose compute, click **Edit**.
   - For job compute, open the job and click **Configure** in the **Compute** section at the bottom right of the page.

   Click the **Advanced** toggle, then the **Logging** tab. Select a destination type and enter a **Log path**. Retry the compute launch or rerun the job to collect logs. See [Compute log delivery](<../configure/_index.md>) for destination requirements.
3. At the log delivery destination, open `<log-path>/<cluster-id>/init_scripts`, where `<log-path>` is the **Log path** from the **Logging** tab. The cluster ID is the value after `/clusters/` in the cluster page's URL.
4. Open the node subdirectories (`<cluster-id>_<container-ip>`). Use the timestamps and script names in the filenames to find the logs for the failed launch. Read the `.stderr.log` files for error output and the `.stdout.log` files for standard output. See [Where are init script logs written?](<../logs.md#init-script-log>) for log access examples.
5. If the script could not be loaded, verify that it exists at the configured init script path and that the identity used by the cluster can read it. The identity depends on the cluster's access mode. See [Cluster-scoped init scripts](<../cluster_scoped.md>).
6. If the script ran but exited with a non-zero status, find the failing command in the log output. For package installation failures, check that the package repositories are reachable from the cluster's network.

**Recommended fix**

Correct the path, permissions, or failing command identified in the logs, then retry the cluster launch. If the failure persists, contact Databricks support with the cluster ID, failing script path, and relevant log output.

## INSTANCE\_POOL\_MAX\_CAPACITY\_REACHED

The instance pool has reached its configured maximum capacity limit and cannot provide additional instances.

**Example error message**

```
Instance pool is full, please consider increasing the pool size
```

**Troubleshooting steps**

1. Check the instance pool configuration for the maximum capacity setting.
2. Review how many instances are currently in use from the pool.
3. Identify which clusters are using the pool.
4. Check whether there are idle instances that can be freed.

**Recommended fix**

Increase the instance pool maximum capacity, create additional instance pools to distribute load, terminate idle clusters using the pool, or configure clusters to use different pools. Review pool sizing based on concurrent workload requirements.

## INSTANCE\_POOL\_NOT\_FOUND

The cluster references an instance pool that does not exist or is no longer active.

**Example error message**

```
Instances could not be provisioned for the cluster since the instance pool is no longer active
```

**Troubleshooting steps**

1. Verify the instance pool ID in the cluster configuration.
2. Check whether the instance pool was deleted or deactivated.
3. Review cluster and job configurations for stale instance pool references.
4. Confirm the instance pool exists in the same workspace as the cluster.

**Recommended fix**

Update the cluster configuration to use an existing instance pool, or remove the instance pool reference to launch instances directly. Recreate the instance pool if needed. Contact Databricks support if the instance pool should exist but cannot be found.
