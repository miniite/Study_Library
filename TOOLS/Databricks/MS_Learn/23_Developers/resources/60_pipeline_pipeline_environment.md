---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/60_pipeline_pipeline_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - pipeline - pipeline.environment

[← pipeline - pipeline.deployment](<59_pipeline_pipeline_deployment.md>) · [pipeline - pipeline.event\_log →](<61_pipeline_pipeline_event_log.md>) · section 60/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 60/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Environment specification for installing dependencies on serverless compute.

| Key | Type | Description |
| --- | --- | --- |
| `dependencies` | Sequence | A list of pip dependencies, as supported by the version of pip in this environment. Each dependency is a [pip requirement file line](https://pip.pypa.io/en/stable/reference/requirements-file-format/). |
| `environment_version` | String | (Public Preview) The environment version of the serverless Python environment used to execute customer Python code, for example `4`. Each environment version includes a specific Python version and a curated set of pre-installed libraries with defined versions, providing a stable and reproducible execution environment. Databricks supports a three-year lifecycle for each environment version. For available versions and their included packages, see [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/). *Added in Databricks CLI version 0.294.0* |
