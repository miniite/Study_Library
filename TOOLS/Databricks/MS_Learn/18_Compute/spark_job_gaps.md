---
id: "TOOLS/Databricks/MS_Learn/18_Compute/spark_job_gaps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-job-gaps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Gaps between Spark jobs

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-job-gaps)

<!-- explainer:start -->
> **From Microsoft Learn** - Find why the Spark UI jobs timeline shows gaps between Spark jobs, from no work or complex plans to non-Spark code, an overloaded driver, or cluster issues.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-job-gaps](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-job-gaps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A gap in the jobs timeline is a period when no Spark job is running. During a gap, the workers are usually idle, but you still pay for the cluster. If gaps make up a large share of a workload's runtime, the workload takes longer and costs more than the Spark work alone requires.

Use this page when the [jobs timeline](<jobs_timeline.md>) shows gaps of a minute or more in the middle of a pipeline, for example:

![Job Gaps](<../_media/job_gaps_34daa1_11ebbd.png>)

Short gaps are expected while the driver coordinates work. If the timeline shows a different pattern such as long jobs, review the [jobs timeline](<jobs_timeline.md>) for other patterns and use the other pages in this guide to diagnose the issue. See [Diagnose cost and performance issues using the Spark UI](<spark_ui_guide.md>).

To decide whether the gaps are expected, figure out what the cluster is doing during them. The most common causes are:

- [No work](#no-work)
- [Complex execution plan](#complex-execution-plan)
- [Execution of non-Spark code](#execution-of-non-spark-code)
- [Driver is overloaded](#driver-is-overloaded)
- [Cluster is malfunctioning](#cluster-is-malfunctioning)

## No work

On [all-purpose compute](<compute.md>), gaps usually mean the cluster has no work to do. For example, users submit queries intermittently, so the cluster sits idle between them. To reduce costs, Databricks recommends using [serverless compute](<serverless.md>), where you don't pay for idle time.

## Complex execution plan

A driver might take a long time to build and process a complex execution plan. No Spark jobs run during that time, so it appears as a gap in the jobs timeline. For example, calling `withColumn()` in a loop creates a very expensive plan. To fix this, simplify the code. Use `selectExpr()` to combine multiple `withColumn()` calls into one expression, or convert the code to SQL. You can embed the SQL in Python code and use Python string functions to build the query.

## Execution of non-Spark code

Spark code uses SQL or a Spark API such as [PySpark](https://spark.apache.org/docs/latest/api/python/index.html). Code that doesn't use Spark appears in the timeline as gaps. For example, a Python loop that calls native Python functions runs outside Spark. If you aren't sure whether your code runs Spark, run it interactively in a notebook. If the code uses Spark, you see Spark jobs under the cell:

![Spark Execution](<../_media/spark_execution_b399c6_da4a47.png>)

To check whether those jobs are still running, expand the **Spark Jobs** drop-down under the cell. If the code doesn't use Spark, the cell shows no **Spark Jobs**, or none of the jobs are running. If you can't run the code interactively, add logging to the code and match the gaps to sections of the code by timestamp. That approach might be tricky.

If the timeline shows gaps from running non-Spark code, the workers sit idle during the gaps, but you still pay for them. If this is unintentional, rewrite the code to use Spark and fully utilize the cluster:

- If you're new to Spark, see [Tutorial: Load and transform data using Apache Spark DataFrames](<../22_Apache_Spark/dataframes/_index.md>).
- If the code uses Python, see [PySpark basics](<../22_Apache_Spark/basics/_index.md>).
- If the code uses pandas, use the [pandas API on Spark](<../22_Apache_Spark/pandas_on_spark.md>).

If the non-Spark code is necessary, consider [serverless compute](<serverless.md>), where you don't pay for idle time. This approach might significantly reduce the cost.

## Driver is overloaded

To check whether the driver is overloaded, look at the cluster metrics. On Databricks Runtime 13.0 and above, click **Metrics**, as highlighted in this screenshot:

![New Cluster Metrics](<../_media/new_cluster_metrics_2e07cf_f795a2.png>)

In the **Server load distribution visualization**, check whether the driver is heavily loaded. The visualization has a block of color for each machine in the cluster. Red indicates heavy load, and blue indicates no load.

The preceding screenshot shows a mostly idle cluster. If the driver is overloaded, the visualization looks similar to this:

![New Metrics, Busy Driver](<../_media/new_cluster_metrics_heavy_0b4cef_a1190b.jpeg>)

In this example, one square is red, while the others are blue. Hover over the red square to verify that it represents the driver.

To fix an overloaded driver, see [Spark driver overloaded](<spark_driver_overloaded.md>).

## Cluster is malfunctioning

Clusters rarely malfunction, and when they do, the cause might be difficult to find. Restart the cluster to see whether that resolves the issue. To check the logs for anything suspicious, use the **Event log** and **Driver logs** tabs, highlighted in the following screenshot:

![Getting Driver Logs](<../_media/cluster_logs_813acb_8ce1cc.png>)

To access the worker logs, enable [cluster log delivery](<configure/_index.md>). You can also change the log level, which might require help from your Databricks account team.
