---
id: "TOOLS/Databricks/MS_Learn/23_Developers/work_tasks/01_Lifecycle_of_a_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Declarative Automation Bundles - Lifecycle of a bundle

[← overview](<_index.md>) · [Step 1: Create a bundle →](<02_Step_1_Create_a_bundle.md>) · section 1/6 of [Develop Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about the steps for creating and managing Declarative Automation Bundles. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To understand how to effectively use bundles, you need to understand the basic lifecycle of a bundle:

1. The bundle skeleton is [created](#create) based on a project.
2. The bundle project is [developed](#develop) locally. A bundle contains configuration files that define infrastructure and workspace settings such as deployment targets, settings for Databricks resources such as jobs and pipelines, as well as source files and other artifacts.
3. The bundle project is [validated](#validate). Validation verifies the settings and resource definitions in the bundle configuration against the corresponding object schemas to ensure the bundle is deployable to Databricks.
4. The bundle is [deployed](#deploy) to a target workspace. Most commonly a bundle is first deployed to a user's personal dev workspace for testing. Once testing of the bundle is finished, the bundle can be deployed to staging, then production targets.
5. Workflow resources defined in the deployed bundle can be [run](#run). For example, you can run a job.
6. If the bundle is no longer being used, it can be permanently [destroyed](#destroy).

You use the [Databricks CLI bundle commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands) to create, validate, deploy, run, and destroy bundles, as described in the following sections.
