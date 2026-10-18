---
id: "TOOLS/Databricks/MS_Learn/18_Compute/logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/init-scripts/logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Init script logging

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how init script events are logged on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/init-scripts/logs](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Init script start and finish events are captured in cluster event logs. Details are captured in cluster logs. Global init script create, edit, and delete events are also captured in account-level diagnostic logs.

## Init script events

[Cluster event logs](<clusters_manage/_index.md>) capture two init script events: `INIT_SCRIPTS_STARTED` and `INIT_SCRIPTS_FINISHED`, indicating which scripts are scheduled for execution and which have completed successfully. `INIT_SCRIPTS_FINISHED` also captures execution duration.

Global init scripts are indicated in the log event details by the key `"global"` and cluster-scoped init scripts are indicated by the key `"cluster"`.

Note

Cluster event logs do not log init script events for each cluster node; only one node is selected to represent them all.

## Where are init script logs written?

If [cluster log delivery](<configure/_index.md>) is configured for a cluster, the init script logs are written to `/<cluster-log-path>/<cluster-id>/init_scripts`.

Logs for each container in the cluster are written to a subdirectory called `init_scripts/<cluster-id>_<container-ip>`.

For example, if the log path is set to the Unity Catalog volume `/Volumes/<catalog>/<schema>/<volume>`, the path to the logs for a specific container would be: `/Volumes/<catalog>/<schema>/<volume>/<cluster-id>/init_scripts/<cluster-id>_<container-ip>`.

You can view the logs using the [File system utility (dbutils.fs)](<../23_Developers/databricks_utils/_index.md>) or the [`fs` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands). For example, to list the logs for cluster `1001-234039-abcde739` delivered to the volume `/Volumes/<catalog>/<schema>/<volume>`:

```bash
databricks fs ls dbfs:/Volumes/<catalog>/<schema>/<volume>/1001-234039-abcde739/init_scripts
```

```console
1001-234039-abcde739_10_97_225_166
1001-234039-abcde739_10_97_231_88
1001-234039-abcde739_10_97_244_199
```

```bash
databricks fs ls dbfs:/Volumes/<catalog>/<schema>/<volume>/1001-234039-abcde739/init_scripts/1001-234039-abcde739_10_97_225_166
```

```console
<timestamp>_<log-id>_<init-script-name>.sh.stderr.log
<timestamp>_<log-id>_<init-script-name>.sh.stdout.log
```

When cluster log delivery is not configured, logs are written to `/databricks/init_scripts`. You can use standard shell commands in a notebook to list and view the logs:

```bash
%sh
ls /databricks/init_scripts/
cat /databricks/init_scripts/<timestamp>_<log-id>_<init-script-name>.sh.stdout.log
```

Every time a cluster launches, it writes a log to the init script log folder.

Important

Any user who creates a cluster and enables cluster log delivery can view the `stderr` and `stdout` output from global init scripts. You should ensure that your global init scripts do not output any sensitive information.

## Init script events in diagnostic logs

Azure Databricks diagnostic logs capture global init script create, edit, and delete events under the event type `globalInitScripts`. See [Global init scripts events](<../25_Administration/audit_logs_05dc40/_index.md>).
