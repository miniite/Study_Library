---
id: "TOOLS/Databricks/MS_Learn/18_Compute/standard_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/standard-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard compute overview

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about standard compute access mode for collaborative data engineering and analytics workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/standard-overview](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides an overview of standard compute.

## What is standard compute?

Standard compute is compute configured with standard access mode. Standard compute resources can be used by any user given permission to do so.

Standard compute is recommended for most workloads. Standard compute allows any number of users to attach and concurrently execute workloads on the same compute resource, providing cost savings and simplified compute management. Standard compute runs user code in full isolation with no access to lower-level resources.

### Access mode selection

Access mode is configured when creating an all-purpose or job compute resource. The access mode setting is under the **Advanced** section in the compute UI and represented by `data_security_mode` in the API.

By default in the UI, access mode is set to **Auto**, which means the access mode is automatically chosen for you based on your selected Databricks Runtime. Auto defaults to **Standard** unless a machine learning runtime, a GPU instance type, or a Databricks Runtime lower than 14.3 is selected, in which case **Dedicated** is used.

## When to use standard compute

Standard compute is recommended for most workloads, including:

- **General data engineering and ETL pipelines**: Most data processing workloads
- **Collaborative data science projects**: Teams working together on analysis and model development
- **Interactive data exploration**: Ad-hoc analysis and notebook-based development
- **Cost optimization**: When you want to share compute resources across multiple users

Choose dedicated compute only for specialized workloads requiring privileged machine access, RDD APIs, distributed ML, GPUs, or R. For a list of standard compute limitations, see [Standard compute requirements and limitations](<standard_limitations/_index.md>).

## Language and runtime support

Standard compute has the following programming language support:

- Python: Full support for all Databricks Runtime versions
- SQL: Full support for all Databricks Runtime versions
- Scala: Supported on Databricks Runtime 13.3 LTS and above with Unity Catalog
- R: Not supported on standard compute

## Lakeguard for user isolation

Standard compute uses Azure Databricks Lakeguard to provide secure user isolation and data governance. Lakeguard employs advanced code isolation techniques that separate user code from the underlying Spark infrastructure.

For more information, see [How does Databricks enforce user isolation?](<lakeguard.md>).
