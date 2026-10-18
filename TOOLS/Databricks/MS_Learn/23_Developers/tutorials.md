---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/tutorials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles tutorials

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/tutorials)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover tutorials available for learning how to develop Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/tutorials](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/tutorials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) describe Databricks resources such as jobs and pipelines as source files, allow you to include metadata alongside these source files to provision infrastructure and other resources, and provide an end-to-end definition of a project, all packaged as a single deployable project. See [What are Declarative Automation Bundles?](<bundles_ac2b9f.md>).

This page provides an overview of tutorials available to help you learn how to develop Declarative Automation Bundles.

| Tutorial | Description |
| --- | --- |
| [Develop a job with Declarative Automation Bundles](<jobs_tutorial/_index.md>) | Create a bundle to programmatically manage a job. The bundle is created using the Declarative Automation Bundles default bundle template for Python, and consists of a notebook and the definition of a job to run it. You then validate, deploy, and run the deployed job in your Databricks workspace. |
| [Develop pipelines with Declarative Automation Bundles](<pipelines_tutorial/_index.md>) | Create a bundle to programmatically manage a pipeline. The bundle is created using the Declarative Automation Bundles default bundle template for Python, and consists of sample pipeline code, and the definition of the pipeline and job to run it. You then validate, deploy, and run the deployed pipeline in your Databricks workspace. |
| [Build a Python wheel file using Declarative Automation Bundles](<python_wheel/_index.md>) | Build, deploy, and run a Python wheel as part of a Declarative Automation Bundles project. |
| [Build a Scala JAR using Declarative Automation Bundles](<scala_jar.md>) | Build, deploy, and run a Scala JAR as part of a Declarative Automation Bundles project. |
| [Manage Databricks apps using Declarative Automation Bundles](<apps_tutorial/_index.md>) | Develop a Databricks app locally, then configure a bundle to manage deployments of the app to the Databricks workspace. |
| [Declarative Automation Bundles for MLOps Stacks](<mlops_stacks/_index.md>) | Create an MLOps Stacks bundle. An MLOps Stack is an MLOps project on Databricks that follows production best practices out of the box. |
| [Create a bundle manually](<manual_bundle/_index.md>) | Create a bundle from scratch, without using a template. This simple bundle consists of two notebooks and the definition of a Databricks job to run these notebooks. You then validate, deploy, and run the job in your Databricks workspace. |
| [Create a custom bundle template](<template_tutorial.md>) | Create a custom Declarative Automation Bundles template for creating bundles that run a job with a specific Python task on a cluster using a specific Docker container image. For information about custom bundle templates, see [Custom bundle templates](<templates/_index.md>). |
