---
id: "TOOLS/Databricks/MS_Learn/18_Compute/failing_spark_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/failing-spark-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Failing jobs or executors removed

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/failing-spark-jobs)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Spark UI and event log to find why Spark jobs fail or executors are removed, such as autoscaling, spot instance losses, or out-of-memory errors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/failing-spark-jobs](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/failing-spark-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Failed jobs and removed executors both cost time. When an executor is removed, Spark reruns its unfinished tasks. When a Spark job fails, the query or task that runs the job also fails. Use this page to find out why jobs fail or executors are removed, and to decide whether the behavior is expected or a problem to fix.

Use this page when the [jobs timeline](<jobs_timeline.md>) shows failed jobs or removed executors, for example:

![Failing Jobs](<../_media/failing_jobs_beb1ff_b5cde0.png>)

If the timeline doesn't show failed jobs or removed executors, review the [jobs timeline](<jobs_timeline.md>) for other patterns and use the other pages in this guide to diagnose the issue. See [Diagnose cost and performance issues using the Spark UI](<spark_ui_guide.md>).

The most common reasons for executors being removed are:

- **Autoscaling**: In this case it's expected and not an error. See [Enable autoscaling](<configure/_index.md>).
- **Spot instance losses**: The cloud provider is reclaiming your VMs. See [Losing spot instances](<losing_spot_instances.md>).
- **Executors running out of memory**: See [Spark memory issues](<spark_memory_issues.md>).

## Failing jobs

If you see any failing jobs, click them to open their pages. Then scroll down to see the failed stage and a failure reason:

![Failure Reason](<../_media/failed_stage_reason_7d4123_e01441.png>)

You may get a generic error. Click the link in the description to see more details:

![Failure Description](<../_media/failed_stage_description_bd72b8_b91da4.png>)

If you scroll down on this page, you see why each task failed. In this case a memory issue appears to be the cause:

![Failed Tasks](<../_media/failed_tasks_b87fa2_273150.png>)

## Failing executors

To find out why your executors are failing, first check the compute's **Event log** to see whether there's an explanation for the executor failures. For example, if you're using spot instances, the cloud provider may be reclaiming them.

![Event Log](<../_media/event_log_b73cb8_7916bf.png>)

Look for events explaining the loss of executors. For example, you may see messages indicating that the cluster is resizing or spot instances are being lost.

- If you are using spot instances, see [Losing spot instances](<losing_spot_instances.md>).
- If your compute was resized with autoscaling, it's expected and not an error. See [Enable autoscaling](<configure/_index.md>).

If you don't see any information in the event log, go back to the **Spark UI** and click the **Executors** tab:

![Executors tab](<../_media/executors_2fe8d2_fb4edf.png>)

Here you can get the logs from the failed executors:

![Example of failed executors](<../_media/failed_executors_cf4af6_699042.png>)

## Next step

If you've gotten this far, the likeliest explanation is a memory issue. The next step is to dig into memory issues. See [Spark memory issues](<spark_memory_issues.md>).
