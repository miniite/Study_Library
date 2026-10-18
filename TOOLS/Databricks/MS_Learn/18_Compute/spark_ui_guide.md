---
id: "TOOLS/Databricks/MS_Learn/18_Compute/spark_ui_guide"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose cost and performance issues using the Spark UI

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Spark UI to diagnose slow or expensive Spark workloads on Azure Databricks, starting from the jobs timeline and narrowing down to the root cause.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a pipeline or query runs longer or costs more than you expect, the cause is often hard to see from the code alone. The Spark UI shows what the cluster actually did: which jobs ran, how long each stage took, how much data moved, and where tasks failed. This guide describes patterns in the Spark UI and explains which page to read next for each pattern. If you aren't familiar with the concepts of driver, workers, executors, stages, and tasks, review the Spark architecture before you start.

## When to use this guide

Use this guide when a workload that runs on a cluster has any of these symptoms:

- A job, pipeline, or query takes longer than expected or longer than it used to.
- A workload costs more than expected for the amount of data it processes.
- Jobs or executors fail, and the error message doesn't identify the cause.

## Using this guide

Start with the jobs timeline. The timeline shows the overall shape of the workload, and each pattern links to the page that diagnoses that pattern. Follow the links at the end of each page to move through the guide. To diagnose a slow workload, follow these steps in order:

1. [Use the Jobs Timeline to identify major issues](<jobs_timeline.md>)
2. [Look at longest stage](<long_spark_stage.md>)
3. [Look for skew or spill](<long_spark_stage_page.md>)
4. [Determine if longest stage is I/O bound](<long_spark_stage_io.md>)
5. [Look for other causes of slow stage runtime](<slow_spark_stage_low_io.md>)

If the jobs timeline shows failing jobs, long gaps between jobs, or many small jobs, skip the remaining steps and follow the link on the timeline page to the page for that pattern.

## How to open the Spark UI

1. Navigate to your cluster's page:

   ![Navigate to Compute](<../_media/open_spark_ui_1_72442d_d60e63.png>)
2. Click **Spark UI**:

   ![Navigate to SparkUI](<../_media/open_spark_ui_2_73fb94_3f3e0b.png>)

## Next step

Next, review the event timeline to find out more about your pipeline or query. See [Jobs timeline](<jobs_timeline.md>).
