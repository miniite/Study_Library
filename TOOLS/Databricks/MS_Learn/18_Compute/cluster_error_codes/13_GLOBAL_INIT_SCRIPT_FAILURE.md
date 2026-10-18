---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_error_codes/13_GLOBAL_INIT_SCRIPT_FAILURE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute termination error codes - GLOBAL\_INIT\_SCRIPT\_FAILURE

[← EOS\_SPARK\_IMAGE](<12_EOS_SPARK_IMAGE.md>) · [HIVEMETASTORE\_CONNECTIVITY\_FAILURE →](<14_HIVEMETASTORE_CONNECTIVITY_FAILURE.md>) · section 13/33 of [Classic compute termination error codes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/33)** - Troubleshoot common cluster termination error codes in Databricks, including cloud-specific errors for AWS, Azure, and GCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes](https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A [global init script](<../global.md>), which a workspace admin configures to run on every applicable cluster in the workspace, failed to run at startup, preventing the cluster from launching. Global init scripts run on dedicated (single-user) and no-isolation clusters, but not on standard (shared) clusters. Because the script runs on every applicable cluster, a single failure can block cluster launches across the workspace. This points to the script or its configuration rather than a problem on the Azure Databricks side. There are two failure modes:

- The script could not be fetched. Azure Databricks could not read the script from its configured location, often because the file does not exist at that path or its identity lacks permission to read it.
- The script ran and exited with a non-zero status.

Global init scripts are managed by workspace admins, so resolving this may require an admin to do so rather than the user launching the cluster. A failure in a [cluster-scoped init script](<../cluster_scoped.md>) instead surfaces as [INIT\_SCRIPT\_FAILURE](#init-script-failure).

**Example error message**

```
An admin configured global init script failed. Global init script [REDACTED] failed: Script exit status is non-zero
```

**Troubleshooting steps**

1. Read the init script output in the init script logs to find which global script failed and why. See [Init script logging](<../logs.md>).
2. If the script could not be fetched, verify it still exists at the configured path and that its identity has permission to read it and any files it references from storage.
3. If the script ran and exited non-zero, review its output for the failing command. If it installs packages, confirm the package repositories are reachable from the cluster's network.

**Recommended fix**

Have a workspace admin fix the cause identified in the init script logs: correct the script's path or storage permissions if it could not be fetched, or fix the failing command if it ran and exited with a non-zero status. Contact Databricks support if the script and its configuration appear correct.
