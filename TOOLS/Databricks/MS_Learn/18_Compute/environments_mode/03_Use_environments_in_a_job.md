---
id: "TOOLS/Databricks/MS_Learn/18_Compute/environments_mode/03_Use_environments_in_a_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies using environments - Use environments in a job

[← Select a base environment](<02_Select_a_base_environment.md>) · [overview ↑](<_index.md>) · section 3/3 of [Manage dependencies using environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use environments to manage dependencies at the workload level on classic compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode](https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For job tasks that run on a classic compute resource that uses the **Environments** dependency mode, configure dependencies with a job environment specification. A job environment specifies a base environment and any additional dependencies that one or more tasks can reference.

To configure an environment for a job task, complete the following steps:

1. Create or edit a task in a job.
2. Under **Compute**, select an existing classic compute resource that uses the **Environments** dependency mode, or add classic jobs compute.
3. If you add classic jobs compute, expand **Advanced**.
4. Click **Dependencies**.
5. For **Dependency mode**, select **Manual** and **Environments**, or keep **Auto** if it resolves to **Environments**.
6. Under **Environment and Libraries** in the task configuration, configure an environment for the task. See [Configure environment for job tasks](<../dependencies/_index.md>) for the options available to each task type.

Tasks that run on a classic compute resource that uses the **Environments** dependency mode do not support the **Dependent libraries** task setting. Add dependencies to the environment instead.

## Limitations

The **Environments** dependency mode supports Python workloads and dependencies in interactive notebooks and job tasks. The following limitations apply:

- Spark JAR tasks are not supported on a classic compute resource that uses the **Environments** dependency mode.
- Running `%scala` code fails.
- All standard access mode limitations apply, including no support for R. See [Standard compute requirements and limitations](<../standard_limitations/_index.md>).

### Incompatible settings

When **Environments** dependency mode is enabled, the following compute settings are disabled:

- Docker (Azure Databricks Container Services)
- Spark environment variables
- Init scripts
- Cluster libraries
