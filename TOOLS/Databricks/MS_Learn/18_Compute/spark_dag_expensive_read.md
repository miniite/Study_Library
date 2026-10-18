---
id: "TOOLS/Databricks/MS_Learn/18_Compute/spark_dag_expensive_read"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-dag-expensive-read"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Identify an expensive read in the SQL DAG

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-dag-expensive-read)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the SQL DAG in the Spark UI to find which table or file scan causes high input in a Spark stage, so you can reduce the data the stage reads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-dag-expensive-read](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-dag-expensive-read); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a stage spends most of its time reading data, find which table or files it reads before you optimize the read. The stage page shows how much data a stage reads, but not where the data comes from. The SQL DAG connects the stage to the scan that reads the data.

Use this page when the longest stage has [high input](<long_spark_stage_io.md#high-input>). If the stage's input isn't high, check its output and shuffle in [Spark stage high I/O](<long_spark_stage_io.md>) and use the other pages in this guide to diagnose the issue. See [Diagnose cost and performance issues using the Spark UI](<spark_ui_guide.md>).

## Getting to the DAG

To find the scan that reads the data:

1. On the job page, note the ID of the stage that performs the read. In this example, the stage ID is 194:

   ![Stage ID](<../_media/stage_id_4bfd13_11c44e.png>)
2. Scroll to the top of the job page and click **Associated SQL Query**:

   ![SQL ID](<../_media/stage_to_sql_f11542_b4632d.png>)

   The SQL DAG appears. If it doesn't, scroll to find it:

   ![SQL DAG](<../_media/sql_dag_8ad0c3_5cf17f.png>)
3. Find the stage in the DAG. If the DAG doesn't make the data source clear, look for the node labeled with the stage ID you noted:

   ![SQL Stage in DAG](<../_media/stage_in_dag_36429f_41dd38.png>)
4. Find the **Scan** node for that stage. In this example, the stage reads a table named `transactions`:

   ![Scan in DAG](<../_media/scan_node_4fa163_1784ec.png>)

   To see the location of the data that the node reads, click or hover over the node.

## Next step

After you identify the data the stage reads, choose an approach to reduce or speed up the read. See [High input](<long_spark_stage_io.md#high-input>).
