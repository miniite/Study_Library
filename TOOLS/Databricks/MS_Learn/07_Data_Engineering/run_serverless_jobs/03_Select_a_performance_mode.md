---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_serverless_jobs/03_Select_a_performance_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run your Lakeflow Jobs with serverless compute for workflows - Select a performance mode

[← Select a serverless usage policy](<02_Select_a_serverless_usage_policy.md>) · [View query details for job runs →](<04_View_query_details_for_job_runs.md>) · section 3/4 of [Run your Lakeflow Jobs with serverless compute for workflows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Run Lakeflow Jobs on serverless compute for workflows: Azure Databricks manages and scales compute, with autoscaling and Photon enabled automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can choose how fast your job's serverless tasks run using the **Performance optimized** setting in the job details page.

- When **Performance optimized** is disabled, the job uses standard performance mode. This mode uses less compute to reduce costs, making it suitable for workloads that can tolerate slightly higher startup latency of 4 to 6 minutes, depending on compute availability and optimized scheduling.
- When **Performance optimized** is enabled, the job starts and runs faster. This mode is designed for time-sensitive workloads.

Both modes use the same SKU, but standard performance mode consumes fewer DBUs, reflecting lower compute usage.

To configure the **Performance optimized** setting in the UI, a job must have at least one serverless task. This setting only affects the serverless tasks within the job.

## Set Spark configuration parameters

To automate the configuration of Spark on serverless compute, Databricks allows setting only specific Spark configuration parameters. For the list of allowable parameters, see [Supported Spark configuration parameters](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/#supported-spark-config).

You can set Spark configuration parameters at the session level only. To do this, set them in a notebook and add the notebook to a task included in the same job that uses the parameters. See [Set Spark configuration properties on Azure Databricks](<../../22_Apache_Spark/conf.md>).

## Configure environments and dependencies

To learn how to install libraries and dependencies using serverless compute, see [Configure the serverless environment](<../../18_Compute/dependencies/_index.md>).

To pass environment variables to the application code in your tasks, see [Configure environment variables for serverless jobs](<../environment_variables/_index.md>).

## Configure high memory for notebook tasks

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can configure notebook tasks to use a higher memory size. To do this, configure the **Memory** setting in the notebook's **Environment** side pane. See [Use high memory serverless compute](<../../18_Compute/dependencies/_index.md>).

High memory is only available for notebook task types.

## Configure serverless compute auto-optimization to disallow retries

Serverless compute for workflows auto-optimization automatically optimizes the compute used to run your jobs and retries failed tasks. Auto-optimization is enabled by default, and Databricks recommends leaving it enabled to ensure critical workloads run successfully at least once. However, if you have workloads that must be executed at most once, for example, jobs that are not idempotent, you can turn off auto-optimization when adding or editing a task:

1. Next to **Retries**, click **Add** (or ![Edit Icon](<../../_media/edit_icon_f2a7d2_b3efac.png>) if a retry policy already exists).
2. In the **Retry Policy** dialog, uncheck **Enable serverless auto-optimization (may include additional retries)**.
3. Click **Confirm**.
4. Click **Save task**.

## Monitor the cost of jobs that use serverless compute for workflows

You can monitor the cost of jobs that use serverless compute for workflows by querying the [billable usage system table](<../../25_Administration/billing/_index.md>). This table is updated to include user and workload attributes about serverless costs. See [Billable usage system table reference](<../../25_Administration/billing/_index.md>).

For information on current pricing and any promotions, see the [Workflows pricing page](https://www.databricks.com/product/pricing/jobs).
