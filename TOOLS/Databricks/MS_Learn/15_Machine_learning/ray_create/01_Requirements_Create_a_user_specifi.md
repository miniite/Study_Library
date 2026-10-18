---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray_create/01_Requirements_Create_a_user_specifi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and connect to Ray clusters on Azure Databricks - Requirements + Create a user-specific Ray cluster in a Azure Databricks cluster

[← overview](<_index.md>) · [Starting a global mode Ray cluster →](<02_Starting_a_global_mode_Ray_cluster.md>) · section 1/3 of [Create and connect to Ray clusters on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to create a Ray cluster and run Ray applications in Azure Databricks with the Ray on Spark API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To create a Ray cluster, you must have access to a Databricks all-purpose compute resource with the following settings:

- Databricks Runtime 12.2 LTS ML and above.
- Dedicated (formerly single user) or no isolation shared [access modes](<../../18_Compute/configure/10_Advanced_settings.md#access-modes>):

- For Ray on serverless GPU compute (currently in Beta), see [Ray on AI Runtime](<../ray/_index.md>).

## Install Ray

With Databricks Runtime ML 15.0 onwards, Ray is preinstalled on Azure Databricks clusters.

For runtimes released prior to 15.0, use pip to install Ray on your cluster:

```
%pip install ray[default]>=2.3.0
```

To create a Ray cluster, use the [ray.util.spark.setup\_ray\_cluster](https://docs.ray.io/en/latest/cluster/vms/user-guides/community/spark.html#ray.util.spark.setup_ray_cluster) API.

Note

When you create a Ray cluster in a notebook, it is only available to the current notebook user. The Ray cluster is automatically shut down after the notebook is detached from the cluster or after 30 minutes of inactivity (no tasks have been submitted to Ray). If you want to create a Ray cluster that is shared with all users and is not subject to an actively running notebook, use the `ray.util.spark.setup_global_ray_cluster` API instead.

### Fixed-size Ray cluster

In any Azure Databricks notebook that is attached to a Azure Databricks cluster, you can run the following command to start a fixed-size Ray cluster:

```python
import ray
from ray.util.spark import setup_ray_cluster, shutdown_ray_cluster

setup_ray_cluster(
  max_worker_nodes=1,
  collect_log_to_path="/Volumes/<catalog>/<schema>/<volume>/path/to/ray_collected_logs"
)

# Pass any custom Ray configuration with ray.init
ray.init(ignore_reinit_error=True)
```

### Auto-scaling Ray cluster

To learn how to start an auto-scaling Ray cluster, see [Scale Ray clusters on Azure Databricks](<../scale_ray.md>).
