---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing resources to a bundle

**Learn page, split into 5 sections** · `upgrade-and-migration-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to generate bundle resource configuration for an existing resource, such as a job or pipeline, add it to a bundle and bind to the existing resource in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When building your bundle, you may want to include Databricks resources that already exist and are fully configured in the remote workspace. You can use the Databricks CLI `bundle generate` command to quickly autogenerate configuration in your bundle for existing apps, dashboards, jobs, and pipelines. See [databricks bundle generate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#generate). Configuration that you can copy and manually paste into bundle resource configuration files is available in the Databricks UI for some resources, such as jobs and pipelines.

After you have generated configuration for a resource in your bundle and deployed the bundle, use the `bundle deployment bind` command to bind a resource in your bundle to the corresponding resource in the workspace. See [databricks bundle deployment bind](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#bind).

This page provides simple examples that use the Databricks CLI or UI to generate or retrieve bundle resource configuration. For details about resource definitions in bundles, see [Declarative Automation Bundles resources](<../resources/_index.md>).

Tip

You can add existing resources to bundles in the workspace using the Databricks UI. See [Add an existing resource to a bundle](<../workspace_author/_index.md>).

## Sections (read in order)

1. [Generate configuration for an existing job or pipeline using the Databricks CLI](<01_Generate_configuration_for_an_exis.md>)
2. [Retrieve an existing job definition using the UI](<02_Retrieve_an_existing_job_definitio.md>)
3. [Retrieve an existing pipeline definition using the UI](<03_Retrieve_an_existing_pipeline_defi.md>)
4. [Bind a resource to its remote counterpart](<04_Bind_a_resource_to_its_remote_coun.md>)
5. [Migrate a resource that exists in two workspaces](<05_Migrate_a_resource_that_exists_in.md>)
