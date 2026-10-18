---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/serverless"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/serverless"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a serverless pipeline

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/serverless)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure serverless Lakeflow pipelines on Azure Databricks-managed compute: requirements, performance modes, serverless features, and converting pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/serverless](https://learn.microsoft.com/en-us/azure/databricks/ldp/serverless); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless pipelines run on Azure Databricks-managed compute, removing most infrastructure configuration.

Databricks recommends developing new pipelines using serverless. Some workloads might require configuring classic compute or working with the legacy Hive metastore. For a side-by-side comparison of the two compute types, see [Serverless vs. classic compute for pipelines](<serverless_vs_classic_compute.md>). See also [Configure classic compute for pipelines](<configure_compute.md>) and [Use Lakeflow pipelines with legacy Hive metastore](<hive_metastore.md>).

## Requirements

- Your workspace must have Unity Catalog enabled. Serverless pipelines always use Unity Catalog. See [Use Unity Catalog with pipelines](<unity_catalog/_index.md>).
- Serverless pipelines require the `ADVANCED` product edition. See [Choose a product edition](<configure_pipeline/_index.md>).

- Your workspace must be in a [serverless-enabled region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).

## Recommended configuration for serverless pipelines

Important

Cluster creation permission is not required to configure serverless pipelines. By default, all workspace users can use serverless pipelines.

Serverless pipelines remove most configuration options, as Azure Databricks manages all infrastructure. When you create a new pipeline, the default is to use serverless. To learn how to configure a serverless pipeline, see [Configure pipelines](<configure_pipeline/_index.md>).

You can also convert existing pipelines configured with Unity Catalog to use serverless. See [Convert an existing pipeline to use serverless](#convert).

## Other configuration considerations

The following configuration options are also available for serverless pipelines:

- You might choose to use the **Continuous** pipeline mode when running pipelines in production. See [Triggered vs. continuous pipeline mode](<pipeline_mode.md>).
- Add **Notifications** for email updates based on success or failure conditions. See [Add email notifications for pipeline events](<monitoring_ui/_index.md>).
- Use the **Configuration** field to set key-value pairs for the pipeline. These configurations serve two purposes:
  - Set arbitrary parameters you can reference in your source code. See [Use parameters with pipelines](<parameters/_index.md>).
  - Configure pipeline settings and Spark configurations. See [Pipeline properties reference](<properties/_index.md>).
- Use the **Preview** channel to test your pipeline against pending runtime changes and trial new features.
- Declare external Python dependencies through the pipeline's **Environment** settings. See [Manage Python dependencies for pipelines](<external_dependencies.md>).

If you need to use an Azure Private Link connection with your serverless Lakeflow pipelines, contact your Databricks representative.

### Serverless usage policy

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Serverless usage policies allow your organization to apply custom tags on serverless usage for granular billing attribution. After you select the **Serverless** checkbox, the **Usage policy** setting appears where you can select the policy you want to apply to the pipeline. The tags are inherited from the serverless usage policy and can only be edited by workspace admins.

Note

After you've been assigned a serverless usage policy, your existing pipelines are not automatically tagged with your policy. You must manually update existing pipelines if you want to attach a policy to them.

For more on serverless usage policies, see [Attribute usage with serverless usage policies](<../25_Administration/budget_policies.md>).

## Select a performance mode

For triggered pipelines, you can select the serverless compute performance mode using the **Performance optimized** setting in the pipeline scheduler. When this setting is disabled, the pipeline uses standard performance mode. Standard performance mode is designed to reduce costs for workloads where a slightly higher launch latency is acceptable. Serverless workloads using standard performance mode typically start within four to six minutes after being triggered, depending on compute availability and optimized scheduling.

When **Performance optimized** is enabled, your pipeline is optimized for performance, resulting in faster startup and execution for time-sensitive workloads.

Both modes use the same SKU, but standard performance mode consumes fewer DBUs, reflecting lower compute usage.

Note

To use standard performance mode with a continuous pipeline, run the pipeline with a continuous job and clear the **Performance optimized** checkbox in the schedule. See [Run a continuous pipeline with a continuous job](<pipeline_mode.md#continuous-with-jobs>) and [Schedule a pipeline with the pipeline UI](<pipeline/_index.md>).

## Serverless pipeline features

In addition to simplifying configuration, serverless pipelines have the following features:

- **Incremental refresh for Materialized views**: Updates for materialized views are refreshed incrementally whenever possible. Incremental refresh has the same results as full recomputation. The update uses a full refresh if results cannot be computed incrementally. See [Incremental refresh for materialized views](<incremental_refresh/_index.md>).

- **Stream pipelining**: To improve utilization, throughput, and latency for streaming data workloads such as data ingestion, microbatches are *pipelined*. In other words, instead of running microbatches sequentially like standard Spark Structured Streaming, serverless Lakeflow pipelines runs microbatches concurrently, improving compute resource utilization. Stream pipelining is enabled by default in serverless pipelines.
- **Vertical autoscaling**: serverless Lakeflow pipelines adds to the horizontal autoscaling provided by Databricks enhanced autoscaling by automatically allocating the most cost-efficient instance types that can run your pipeline without failing because of out-of-memory errors. See [What is vertical autoscaling?](<auto_scaling.md#vertical-autoscaling>)

## Convert an existing pipeline to use serverless

You can convert existing pipelines configured with Unity Catalog to serverless pipelines. Complete the following steps:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Click the **Name** of the pipeline.
3. Click **Settings**.
4. In the right sidebar, under **Compute**, click ![Pencil icon.](<../_media/pencilicon_117838_43d742.svg>).
5. Check the box next to **Serverless**.
6. Click **Save**.

Important

When you enable serverless, any compute settings you have configured for a pipeline are removed. If you switch a pipeline back to non-serverless updates, you must reconfigure the desired compute settings to the pipeline configuration.

## Find the DBU usage of a serverless pipeline

You can find the DBU usage of serverless Lakeflow pipelines by querying the billable usage table, part of the Azure Databricks system tables. See [What is the DBU consumption of a serverless pipeline?](<../25_Administration/system_tables_c4c93c/_index.md>).

## Limitations

- For serverless compute limitations, see [Serverless compute limitations](<../18_Compute/limitations/_index.md>). The Structured Streaming trigger limitations described there do not apply to pipeline modes. Serverless pipelines support triggered, continuous, and real-time modes. See [Triggered vs. continuous pipeline mode](<pipeline_mode.md>).
- You cannot manually add compute settings in a `clusters` object in the JSON configuration for a serverless pipeline. Attempting to do so results in an error.
- Manually restarting the Python process (`dbutils.library.restartPython()`) is not supported, so you cannot install or reload dependencies at runtime. See [Manage Python dependencies for pipelines](<external_dependencies.md>).
