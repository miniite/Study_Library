---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/08_Compute_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - Compute metrics

[← View compute logs](<07_View_compute_logs.md>) · [Decommission spot instances →](<09_Decommission_spot_instances.md>) · section 8/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Compute metrics are available for classic all-purpose and jobs compute. To access the compute metrics UI, click the name of an individual compute resource in the compute list and then click the **Metrics** tab.

You can view historical metrics by selecting a time range using the date picker filter. Metrics are collected every minute. You can also get the latest metrics by clicking the **Refresh** button. For more information, see [View compute metrics](<../cluster_metrics.md>).

### Azure Monitor

You can configure an Azure Databricks compute to send metrics to a Log Analytics workspace in Azure Monitor, the monitoring platform for Azure.

Note

If you have deployed the Azure Databricks workspace in your own virtual network and you have configured network security groups (NSG) to deny all outbound traffic that is not required by Azure Databricks, then you must configure an additional outbound rule for the “AzureMonitor” service tag.

## Notebook example: Datadog metrics

![Datadog metrics](<../../_media/datadog_metrics_ddb6cf_e77cc5.png>)

You can install [Datadog](https://www.datadoghq.com/) agents on compute nodes to send Datadog metrics to your Datadog account. The following notebook demonstrates how to install a Datadog agent on a compute using a [compute-scoped init script](<../cluster_scoped.md>).

To install the Datadog agent on all compute, manage the compute-scoped init script using a compute policy.

#### Install Datadog agent init script notebook

[Get notebook](https://docs.databricks.com/notebooks/source/datadog-init-script.html)
