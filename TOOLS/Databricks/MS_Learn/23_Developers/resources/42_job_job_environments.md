---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/42_job_job_environments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.environments

[← job - job.environment\_variables](<41_job_job_environment_variables.md>) · [job - job.git\_source →](<43_job_job_git_source.md>) · section 42/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 42/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

A list of task execution environment specifications that can be referenced by serverless tasks of a job.

Each item in the list is a `JobEnvironment`:

| Key | Type | Description |
| --- | --- | --- |
| `environment_key` | String | The key of an environment. It has to be unique within a job. |
| `spec` | Map | The entity that represents a serverless environment. See [job.environments.spec](#job-environments-spec). |

#### job.environments.spec

**`Type: Map`**

The entity that represents a serverless environment.

| Key | Type | Description |
| --- | --- | --- |
| `client` | String | Deprecated. The client version. |
| `dependencies` | Sequence | List of pip dependencies, as supported by the version of pip in this environment. |
| `environment_version` | String | Required. Environment version used by the environment. Each version comes with a specific Python version and a set of Python packages. The version is a string, consisting of an integer. |
