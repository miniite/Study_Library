---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_pipeline/02_Compute_configuration_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure pipelines - Compute configuration options

[← Pipeline settings + Configure a new pipeline](<01_Pipeline_settings_Configure_a_new.md>) · [Set the run-as user →](<03_Set_the_run_as_user.md>) · section 2/4 of [Configure pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Configure Lakeflow pipelines in the workspace UI: source code, target catalog and schema, compute, run-as identity, product edition, and pipeline mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends always using **Enhanced autoscaling**. Default values for other compute configurations work well for many pipelines.

Serverless pipelines remove compute configuration options. For configuration instructions for serverless pipelines, see [Configure a serverless pipeline](<../serverless.md>).

Use the following settings to customize compute configurations:

- Workspace admins can configure a **Cluster policy**. Compute policies allow admins to control what compute options are available to users. See [Select a compute policy](<../configure_compute.md#cluster-policy>).
- You can optionally configure **Cluster mode** to run with **Fixed size** or **Legacy autoscaling**. See [Optimize Lakeflow pipeline cluster utilization with autoscaling](<../auto_scaling.md>).
- For workloads with autoscaling enabled, set **Min workers** and **Max workers** to set limits for scaling behaviors. See [Configure classic compute for pipelines](<../configure_compute.md>).
- You can optionally turn off Photon acceleration. See [What is Photon?](<../../18_Compute/photon.md>).

- Use **Cluster tags** to help monitor costs associated with pipelines. See [Configure compute tags](<../configure_compute.md#tags>).
- Configure **Instance types** to specify the type of virtual machines used to run your pipeline. See [Select instance types to run a pipeline](<../configure_compute.md#instance-types>).
  - Select a **Worker type** optimized for the workloads configured in your pipeline.
  - You can optionally select a **Driver type** that differs from your worker type. This can be useful for reducing costs in pipelines with large worker types and low driver compute utilization or for choosing a larger driver type to avoid out-of-memory issues in workloads with many small workers.
