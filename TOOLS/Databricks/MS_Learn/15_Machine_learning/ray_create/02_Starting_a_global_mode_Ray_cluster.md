---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray_create/02_Starting_a_global_mode_Ray_cluster"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and connect to Ray clusters on Azure Databricks - Starting a global mode Ray cluster

[← Requirements + Create a user-specific Ray cluster in a Azure Databricks cluster](<01_Requirements_Create_a_user_specifi.md>) · [Connect to remote Ray cluster using Ray client →](<03_Connect_to_remote_Ray_cluster_usin.md>) · section 2/3 of [Create and connect to Ray clusters on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to create a Ray cluster and run Ray applications in Azure Databricks with the Ray on Spark API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using Ray 2.9.0 and above, you can create a global mode Ray cluster on a Azure Databricks cluster. A global mode Ray cluster allows all users attached to the Azure Databricks compute resource to also use the Ray cluster. This mode of running a Ray cluster doesn't have the active timeout functionality that a dedicated compute resource has when running a single user Ray cluster instance.

To start a global ray cluster that multiple users can attach to and run Ray tasks on, start by creating a Azure Databricks notebook job and attach it to a shared mode Azure Databricks cluster, then run the following command:

```python
from ray.util.spark import setup_global_ray_cluster

setup_global_ray_cluster(
  max_worker_nodes=2,
  ...
  # other arguments are the same as with the `setup_global_ray` API.
)
```

This is a blocking call that will remain active until you interrupt the call by clicking the “Interrupt” button on the notebook command cell, detaching the notebook from the Azure Databricks cluster, or terminating the Azure Databricks cluster. Otherwise, the global mode Ray cluster will continue to run and be available for task submission by authorized users.
For more information on global mode clusters, see [Ray API Documentation](https://docs.ray.io/en/latest/ray-core/api/index.html).

Global mode clusters have the following properties:

- In a Azure Databricks cluster, you can only create one active global mode Ray cluster at a time.
- In a Azure Databricks cluster, the active global mode Ray cluster can be used by all users in any attached Azure Databricks notebook. You can run `ray.init()` to connect to the active global mode Ray cluster. Because multiple users can access this Ray cluster, resource contention might be an issue.
- Global mode Ray cluster is up until the `setup_ray_cluster` call is interrupted. It does not have an automatic shutdown timeout as single user Ray clusters do.

## Create a Ray GPU cluster

For GPU clusters, these resources can be added to the Ray cluster in the following way:

```python
from ray.util.spark import setup_ray_cluster, shutdown_ray_cluster

setup_ray_cluster(
  min_worker_nodes=2,
  max_worker_nodes=4,
  num_cpus_per_node=8,
  num_gpus_per_node=1,
  num_cpus_head_node=8,
  num_gpus_head_node=1,
  collect_log_to_path="/Volumes/<catalog>/<schema>/<volume>/path/to/ray_collected_logs"
)

# Pass any custom Ray configuration with ray.init
ray.init(ignore_reinit_error=True)
```
