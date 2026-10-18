---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/41_job_job_environment_variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.environment\_variables

[← job - job.email\_notifications](<40_job_job_email_notifications.md>) · [job - job.environments →](<42_job_job_environments.md>) · section 41/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 41/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

(Beta) Named environment-variable entries that tasks can reference by key from `environment_variables_key`. A maximum of 10 entries can be specified per job, and a task can reference at most one entry.

*Added in Databricks CLI version 1.20.0*

Each item in the list is a `JobEnvironmentVariables`:

| Key | Type | Description |
| --- | --- | --- |
| `environment_variables_key` | String | Required. Identifier for this entry. Must be unique within the job's `environment_variables`. Tasks reference it from the task `environment_variables_key`. *Added in Databricks CLI version 1.20.0* |
| `spec` | Map | The environment variable specification. *Added in Databricks CLI version 1.20.0* |
