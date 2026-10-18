---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/06_Performance_settings_Single_node_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Performance settings - Single-node compute

[← Performance settings - Worker node type](<05_Performance_settings_Worker_node_t.md>) · [Performance settings - Enable autoscaling →](<07_Performance_settings_Enable_autosc.md>) · section 6/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Single node** checkbox allows you to create a single node compute resource.

Single node compute is intended for jobs that use small amounts of data or non-distributed workloads such as single-node machine learning libraries. Multi-node compute should be used for larger jobs with distributed workloads.

#### Single node properties

A single node compute resource has the following properties:

- Runs Spark locally.
- Driver acts as both master and worker, with no worker nodes.
- Spawns one executor thread per logical core in the compute resource, minus 1 core for the driver.
- Saves all `stderr`, `stdout`, and `log4j` log outputs in the driver log.
- Can't be converted to a multi-node compute resource.

#### Selecting single or multi node

Consider your use case when deciding between single or multi-node compute:

- Large-scale data processing will exhaust the resources on a single node compute resource. For these workloads, Databricks recommends using multi-node compute.
- A multi-node compute resource can't be scaled to 0 workers. Use single node compute instead.
- GPU scheduling is not enabled on single node compute.
- On single-node compute, Spark cannot read Parquet files with a UDT column. The following error message results:

  ```console
  The Spark driver has stopped unexpectedly and is restarting. Your notebook will be automatically reattached.
  ```

  To work around this problem, disable the native Parquet reader:

  ```python
  spark.conf.set("spark.databricks.io.parquet.nativeReader.enabled", False)
  ```
