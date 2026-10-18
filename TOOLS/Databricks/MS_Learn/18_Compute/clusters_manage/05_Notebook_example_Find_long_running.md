---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/05_Notebook_example_Find_long_running"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - Notebook example: Find long-running compute

[← Restart a compute](<04_Restart_a_compute.md>) · [Compute autostart for jobs and JDBC/ODBC queries →](<06_Compute_autostart_for_jobs_and_JDB.md>) · section 5/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are a workspace admin, you can run a script that determines how long each of your compute has been running, and optionally, restart them if they are older than a specified number of days. Azure Databricks provides this script as a notebook.

The first lines of the script define configuration parameters:

- `min_age_output`: The maximum number of days that a compute can run. Default is 1.
- `perform_restart`: If `True`, the script restarts any compute with age greater than the number of days specified by `min_age_output`. The default is `False`, which identifies long-running compute but does not restart them.
- `secret_configuration`: Replace `REPLACE_WITH_SCOPE` and `REPLACE_WITH_KEY` with a [secret scope and key name](<../../26_Security_compliance/secrets/_index.md>). For more details of setting up the secrets, see the notebook.

Warning

If you set `perform_restart` to `True`, the script automatically restarts eligible compute, which can cause active jobs to fail and reset open notebooks. To reduce the risk of disrupting your workspace's business-critical jobs, plan a scheduled maintenance window and be sure to notify the workspace users.

#### Identify and optionally restart long-running compute

[Get notebook](https://docs.databricks.com/notebooks/source/clusters-long-running-optional-restart.html)
