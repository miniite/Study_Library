---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/06_Compute_autostart_for_jobs_and_JDB"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - Compute autostart for jobs and JDBC/ODBC queries

[← Notebook example: Find long-running compute](<05_Notebook_example_Find_long_running.md>) · [View compute logs →](<07_View_compute_logs.md>) · section 6/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a job assigned to a terminated compute is scheduled to run, or you connect to a terminated compute from a JDBC/ODBC interface, the compute is automatically restarted. See [Configure compute for jobs](<../../07_Data_Engineering/compute.md>) and [JDBC connect](<../../23_Developers/jdbc.md>).

Compute autostart allows you to configure compute to auto-terminate without requiring manual intervention to restart the compute for scheduled jobs. Furthermore, you can schedule compute initialization by scheduling a job to run on a terminated compute.

Before a compute is restarted automatically, [compute](#cluster-level-permissions) and [job](<../../26_Security_compliance/access_control/_index.md>) access control permissions are checked.

Note

If your compute was created in Azure Databricks platform version 2.70 or earlier, there is no autostart: jobs scheduled to run on terminated compute will fail.

## View compute information in the Spark UI

You can view detailed information about Spark jobs by selecting the **Spark UI** tab on the compute details page.

If you restart a terminated compute, the Spark UI displays information for the restarted compute, not the historical information for the terminated compute.

See [Diagnose cost and performance issues using the Spark UI](<../spark_ui_guide.md>) to walk through diagnosing cost and performance issues using the Spark UI.
