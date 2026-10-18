---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray_create/03_Connect_to_remote_Ray_cluster_usin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and connect to Ray clusters on Azure Databricks - Connect to remote Ray cluster using Ray client

[← Starting a global mode Ray cluster](<02_Starting_a_global_mode_Ray_cluster.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create and connect to Ray clusters on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to create a Ray cluster and run Ray applications in Azure Databricks with the Ray on Spark API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Ray version 2.3.0 and above, you can create a Ray cluster using the setup\_ray\_cluster API, and in the same notebook, you can call ray.init() API to connect to this Ray cluster.
To get the remote connection string, use the following:

```python
from ray.util.spark import setup_ray_cluster

_, remote_conn_str = setup_ray_cluster(num_worker_nodes=2, ...)
```

Then, you can connect the remote cluster using the above remote connection string:

```python
import ray
ray.init(remote_conn_str)
```

The Ray client does not support the Ray dataset API defined in the ray.data module. As a workaround, you can wrap your code that calls the Ray dataset API inside a remote Ray task, as shown in the following code:

```python
import ray
import pandas as pd

# Note: This must be run in the same VPC/network as the Spark cluster
# so it can reach this address
ray.init("ray://<ray_head_node_ip>:10001")

@ray.remote
def ray_data_task():
    p1 = pd.DataFrame({'a': [3,4] * 10000, 'b': [5,6] * 10000})
    ds = ray.data.from_pandas(p1)
    return ds.repartition(4).to_pandas()

ray.get(ray_data_task.remote())
```

```
## Connecting the Ray Cluster to the Ray Job CLI

For many developers moving from self-managed Ray solutions to a <Databricks> solution, there is often existing infrastructure tooling built based on the Ray CLI tools. While <Databricks> currently does not support Ray Cluster CLI integration, the Ray Job CLI can be connected through the driver proxy to the Ray cluster running on <Databricks>. For example:

``` shell
ray job submit  --headers '{"cookie" : "DATAPLANE_DOMAIN_SESSIONID=<REDACTED>"}' --address 'https://<DATABRICKS WORKSPACE URL>/driver-proxy/o/<etc>' --working-dir='.' -- python run_task.py
```

The values that need to be configured are the Azure Databricks workspace URL, starting with `https://`, and then the values found after the `/driver-proxy/o/` are found in the Ray Dashboard proxy URL displayed after the Ray cluster is started.

The Ray Job CLI is used for submitting jobs to a Ray cluster from external systems but is not required for submitting jobs on Ray clusters on Azure Databricks. It is recommended that the job be deployed using Lakeflow Jobs, a Ray cluster per application be created, and existing Azure Databricks tooling, such as Azure Databricks Asset Bundles or Workflow Triggers, be used to trigger the job.

## Set a log output location

You can set the argument `collect_log_to_path` to specify the destination path where you want to collect the Ray cluster logs. Log collection runs after the Ray cluster is shut down.

Azure Databricks recommends setting a path starting with `/dbfs/` or Unity Catalog Volume path to preserve the logs even if you terminate the Apache Spark cluster. Otherwise, your logs are not recoverable since the local storage on the cluster is deleted when the cluster is shut down.

After creating a Ray cluster, you can run any Ray application code directly in your notebook. Click **Open Ray Cluster Dashboard in a new tab** to view the Ray dashboard for the cluster.

## Enable stack traces and flame graphs on the Ray Dashboard Actors page

On the Ray Dashboard Actors page, you can view stack traces and flame graphs for active Ray actors. To view this information, use the following command to install py-spy before you start the Ray cluster:

```python
%pip install py-spy
```

## Create and configure best practices

This section covers best practices for creating and configuring Ray clusters.

### Non-GPU workloads

The Ray cluster runs on top of a Azure Databricks Spark cluster. A typical scenario is to use a Spark job and Spark UDF to do simple data preprocessing tasks that do not need GPU resources. Then, use Ray to run complicated machine learning tasks that benefit from GPUs. In this case, Azure Databricks recommends setting the Apache Spark cluster level configuration parameter spark.task.resource.gpu.amount to 0 so that all Apache Spark DataFrame transformations and Apache Spark UDF executions do not use GPU resources.

The benefits of this configuration are the following:

- It increases Apache Spark job parallelism because the GPU instance type usually has many more CPU cores than GPU devices.
- If the Apache Spark cluster is shared with multiple users, this configuration prevents Apache Spark jobs from competing for GPU resources with concurrently running Ray workloads.

### Disable `transformers` trainer MLflow integration if using it in Ray tasks

The `transformers` trainer MLflow integration is enabled by default from within the `transformers` library. If you use Ray train to fine-tune a `transformers` model, Ray tasks will fail due to a credential issue. However, this issue does not apply if you directly use MLflow for training.
To avoid this issue, you can set the `DISABLE_MLFLOW_INTEGRATION` environment variable to 'TRUE' from within the Azure Databricks cluster configuration when starting your Apache Spark cluster.

### Address Ray remote function pickling error

To run Ray tasks, Ray pickles the task function. If you find pickling failed, you must diagnose which part of your code causes the failure. Common causes of pickling errors are the handling of external references, closures, and references to stateful objects.
One of the easiest errors to verify and quickly correct can be remedied by moving import statements within the task function declaration.

For example, `datasets.load_dataset` is a widely used function that is patched in Azure Databricks Runtime driver side, rendering the reference unpickle-able. To address it, you can simply write the task function as follows:

```python
def ray_task_func():
  from datasets import load_dataset  # import the function inside task function
  ...
```

### Disable Ray memory monitor if the Ray task is unexpectedly killed with an out-of-memory (OOM) error

In Ray 2.9.3, Ray memory monitor has several known issues that can cause Ray tasks to be inadvertently stopped without cause.
To address the issue, you can disable the Ray memory monitor by setting the environment variable `RAY_memory_monitor_refresh_ms` to `0` within the Azure Databricks cluster configuration when starting your Apache Spark cluster.

### Applying transformation functions to batches of data

When processing data in batches, it is recommended to use the Ray Data API with the `map_batches` function. This approach can be more efficient and scalable, especially for large datasets or complex computations that benefit from batch processing. Any Spark DataFrame can be converted to a Ray Dataset using the `ray.data.from_spark` API. The processed output from calling this transformation API can be written out to Azure Databricks UC tables using the API `ray.data.write_databricks_table`.

### Using MLflow in Ray tuner, Ray train or customized Ray tasks

Integrating Databricks MLflow and Ray requires Ray 2.41 and above.

To use MLflow with the Ray Tune, Ray Train or customized Ray tasks, set following environmental variables: `DATABRICKS_HOST` and `DATABRICKS_TOKEN`, or set the environmental variables `DATABRICKS_HOST`, `DATABRICKS_CLIENT_ID`, and `DATABRICKS_CLIENT_SECRET` before calling `ray.util.spark.setup_ray_cluster`. The following code shows how to do set these variables.

```python
import os
from ray.util.spark import setup_ray_cluster

os.environ["DATABRICKS_HOST"] = "https://....databricks.com"
os.environ["DATABRICKS_TOKEN"] = "<your PAT token"

setup_ray_cluster(num_cpus_worker_node=2, num_gpus_worker_node=0, max_worker_nodes=1, min_worker_nodes=1)
```

### Use notebook-scoped Python libraries or cluster Python libraries in Ray tasks

Using notebook-scoped Python libraries or cluster Python libraries in remote Ray tasks requires Ray 2.12 and above.

Ray versions 2.11 and below have a known issue where Ray tasks cannot use notebook scoped Python libraries or
cluster Python libraries. For Ray versions 2.11 and below, additional dependencies must pre-install dependencies within the active session by using the `%pip` magic command prior to starting the Ray cluster.

## Additional resources

- [Start a Ray cluster on Azure Databricks](<../start_ray.md>)
- [Scale Ray clusters on Azure Databricks](<../scale_ray.md>)
