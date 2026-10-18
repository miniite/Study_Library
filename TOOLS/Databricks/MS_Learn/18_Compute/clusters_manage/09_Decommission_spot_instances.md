---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/09_Decommission_spot_instances"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - Decommission spot instances

[← Compute metrics](<08_Compute_metrics.md>) · [overview ↑](<_index.md>) · section 9/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because [spot instances](<../configure/_index.md>) can reduce costs, creating compute using spot instances rather than on-demand instances is a common way to run jobs. However, spot instances can be preempted by cloud provider scheduling mechanisms. Preemption of spot instances can cause issues with jobs that are running, including:

- Shuffle fetch failures
- Shuffle data loss
- RDD data loss
- Job failures

You can enable decommissioning to help address these issues. Decommissioning takes advantage of the notification that the cloud provider usually sends before a spot instance is decommissioned. When a spot instance containing an executor receives a preemption notification, the decommissioning process will attempt to migrate shuffle and RDD data to healthy executors. The duration before the final preemption is typically 30 seconds to 2 minutes, depending on the cloud provider.

Databricks recommends enabling data migration when decommissioning is also enabled. Generally, the possibility of errors decreases as more data is migrated, including shuffle fetching failures, shuffle data loss, and RDD data loss. Data migration can also lead to less re-computation and saved costs.

Note

Decommissioning is a best effort and does not guarantee that all data can be migrated before final preemption. Decommissioning cannot guarantee against shuffle fetch failures when running tasks are fetching shuffle data from the executor.

With decommissioning enabled, task failures caused by spot instance preemption are not added to the total number of failed attempts. Task failures caused by preemption are not counted as failed attempts because the cause of the failure is external to the task and will not result in job failure.

### Enable decommissioning

To enable decommissioning on a compute, enter the following properties in the **Spark** tab under **Advanced Options** in the compute configuration UI. For information on these properties, see [Spark configuration](https://spark.apache.org/docs/latest/configuration.html).

- To enable decommissioning for applications, enter this property in the **Spark config** field:

  ```
  spark.decommission.enabled true
  ```
- To enable shuffle data migration during decommissioning, enter this property in the **Spark config** field:

  ```
  spark.storage.decommission.enabled true
  spark.storage.decommission.shuffleBlocks.enabled true
  ```
- To enable RDD cache data migration during decommissioning, enter this property in the **Spark config** field:

  ```
  spark.storage.decommission.enabled true
  spark.storage.decommission.rddBlocks.enabled true
  ```

  Note

  When RDD StorageLevel replication is set to more than 1, Databricks does not recommend enabling RDD data migration since the replicas ensure RDDs will not lose data.
- To enable decommissioning for workers, enter this property in the **Environment Variables** field:

  ```
  SPARK_WORKER_OPTS="-Dspark.decommission.enabled=true"
  ```

### View the decommission status and loss reason in the UI

To access a worker's decommission status from the UI, navigate to the **Spark compute UI - Master** tab.

When the decommissioning finishes, you can view the executor's loss reason in the **Spark UI > Executors** tab on the compute details page.
