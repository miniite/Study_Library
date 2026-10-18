---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure classic compute for pipelines

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure classic compute for Lakeflow pipelines: compute policies, tags, instance types, separate update and maintenance clusters, and single-node compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-compute](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure classic compute for Lakeflow pipelines to control compute policies, instance types, and cluster settings. For a reference of the JSON schema, see the `clusters` definition in the [Pipeline API reference](https://docs.databricks.com/api/workspace/pipelines/create).

Databricks recommends serverless for new pipelines. Choose classic compute when you need specific instance types, custom compute policies, init scripts, an external JDBC driver installed on the cluster, or a workspace outside a serverless-enabled region. See [Configure a serverless pipeline](<serverless.md>).

To create a pipeline that runs on classic compute, users must first have permission to deploy classic compute, either unrestricted creation permission or access to a compute policy. Serverless pipelines do not require compute creation permissions. By default, all workspace users can use serverless pipelines.

For a side-by-side comparison of classic and serverless compute, including which features each supports, see [Serverless vs. classic compute for pipelines](<serverless_vs_classic_compute.md>).

Note

Because the pipeline runtime manages the lifecycle of pipeline compute and runs a custom version of Databricks Runtime, you cannot manually set some compute settings in a pipeline configuration, such as the Spark version or cluster names. See [Cluster attributes that are not user-settable](<properties/_index.md>).

## Select compute for your pipeline

To configure classic compute for your pipeline from the Lakeflow Pipelines Editor:

1. Click **Settings**.
2. In the **Compute** section of the pipeline settings, click ![Pencil icon.](<../_media/pencilicon_117838_43d742.svg>) edit.
3. If it is checked, uncheck **Serverless**.
4. Make any other changes to compute settings, then click **Save**.

This configures your pipeline to use classic compute, and allows you to edit compute settings, as described below.

For more information about the Lakeflow Pipelines Editor, see [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<multi_file_editor/_index.md>).

## Select a compute policy

Workspace admins can configure compute policies to provide users with access to classic compute resources for pipelines. Compute policies are optional. Check with your workspace administrator if you lack the compute privileges required. See [Define limits on Lakeflow pipelines compute](<../25_Administration/policy_definition/_index.md>).

When using the Pipelines API, to ensure that compute policy default values are correctly applied, set `"apply_policy_default_values": true` in the `clusters` definition:

```json
{
  "clusters": [
    {
      "label": "default",
      "policy_id": "<policy-id>",
      "apply_policy_default_values": true
    }
  ]
}
```

## Configure compute tags

You can add custom tags to your pipeline's classic compute resources. Tags allow you to monitor the cost of compute resources used by various groups in your organization. Databricks applies these tags to cloud resources and to usage logs recorded in the [usage system tables](<../25_Administration/billing/_index.md>). You can add tags using the **Cluster tags** UI setting or by editing the JSON configuration of your pipeline.

## Select instance types to run a pipeline

By default, the pipeline selects the instance types for its driver and worker nodes. You can optionally configure the instance types. For example, select instance types to improve pipeline performance or address memory issues when running your pipeline.

Note

Databricks recommends that driver nodes have at least 4 vCPUs and 32 GB of memory. Smaller instances, such as 2-vCPU / 8 GB drivers, can cause driver garbage-collection pauses or startup failures.

To configure instance types when you create or edit a pipeline in the Lakeflow Pipelines Editor:

1. Click the **Settings** button.
2. In the **Compute** section of the pipeline settings, click the ![Pencil icon.](<../_media/pencilicon_117838_43d742.svg>).
3. In the **Advanced settings** section, select the **Worker type** and **Driver type** instance types for the pipeline.

## Configure separate settings for the update and maintenance clusters

Each declarative pipeline has two associated compute resources: an update cluster that processes pipeline updates and a maintenance cluster that runs daily maintenance tasks (including [predictive optimization](<../21_Tables/predictive_optimization/_index.md>)). By default, your compute configurations apply to both of these clusters. Using the same settings for both clusters improves the reliability of maintenance runs by ensuring that required configurations such as data access credentials for a storage location are applied to the maintenance cluster.

To apply settings to only one of the two clusters, add the `label` field to the setting JSON object. There are three possible values for the `label` field:

- `maintenance`: Applies the setting only to the maintenance cluster.
- `updates`: Applies the setting only to the update cluster.
- `default`: Applies the setting to both the update and maintenance clusters. This is the default value if the `label` field is omitted.

If there is a conflicting setting, the setting with the `updates` or `maintenance` label overrides the setting defined with the `default` label.

Note

The daily maintenance cluster is used only in certain cases:

- Pipelines stored in Hive metastore.
- Pipelines in workspaces that have not accepted the serverless compute terms of service. If you need assistance accepting the terms, contact your Databricks representative.

- Pipelines in workspaces that have not correctly configured the [private link to serverless](<../26_Security_compliance/serverless_private_link/_index.md>).

### Example: Define a setting for the update cluster

The following example defines a Spark configuration parameter that is added only to the configuration for the `updates` cluster:

```json
{
  "clusters": [
    {
      "label": "default",
      "autoscale": {
        "min_workers": 1,
        "max_workers": 5,
        "mode": "ENHANCED"
      }
    },
    {
      "label": "updates",
      "spark_conf": {
        "key": "value"
      }
    }
  ]
}
```

Note

To control cost on classic compute, enable enhanced autoscaling (`"mode": "ENHANCED"`) and set realistic `min_workers` and `max_workers` bounds that match your workload, rather than a fixed worker count sized for peak load. See [Optimize Lakeflow pipeline cluster utilization with autoscaling](<auto_scaling.md>).

### Example: Configure instance types for the update cluster

To avoid assigning unnecessary resources to the `maintenance` cluster, this example uses the `updates` label to set the instance types for only the `updates` cluster.

```json
{
  "clusters": [
    {
      "label": "updates",
      "node_type_id": "Standard_D12_v2",
      "driver_node_type_id": "Standard_D3_v2",
      "...": "..."
    }
  ]
}
```

## Delay compute shutdown

To control cluster shutdown behavior, use the `pipelines.clusterShutdown.delay` setting in the pipeline configuration. The following example sets the `pipelines.clusterShutdown.delay` value to 60 seconds:

```json
{
  "configuration": {
    "pipelines.clusterShutdown.delay": "60s"
  }
}
```

The default value for `pipelines.clusterShutdown.delay` depends on the [update run behavior](<updates/_index.md>): `0 seconds` for updates that use automatic retry and restart behavior, and `2 hours` for ad-hoc updates that use fast-start, debugging-focused behavior.

Note

Because pipeline compute resources automatically shut down when not in use, you cannot use a compute policy that sets `autotermination_minutes`. This results in an error.

## Create a single node compute

A [single node compute](<../18_Compute/configure/_index.md>) has a driver node that acts as both master and worker. This is intended for workloads that use small amounts of data or are not distributed.

To create a single-node compute, set `num_workers` to 0. For example:

```json
{
  "clusters": [
    {
      "num_workers": 0
    }
  ]
}
```
