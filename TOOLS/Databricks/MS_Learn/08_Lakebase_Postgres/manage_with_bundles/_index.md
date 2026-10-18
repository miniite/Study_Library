---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_with_bundles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Lakebase with Declarative Automation Bundles

**Learn page, split into 4 sections** · `get-started` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started with Declarative Automation Bundles to create Lakebase projects, branches, and endpoints, and learn how to manage them using infrastructure as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Declarative Automation Bundles support for Lakebase is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This guide helps you get started with Declarative Automation Bundles to manage Lakebase resources using infrastructure as code. You'll create a Lakebase project, add a development branch and endpoint, and learn how to manage these resources declaratively. This is a typical workflow for programmatically managing Azure Databricks resources in development and testing environments.

For the complete bundle resource reference and all available configuration options, see [bundle resources](<../../23_Developers/resources/_index.md>).

Note

`postgres_projects` is the Declarative Automation Bundles resource for Lakebase. If you have existing automation using `database_instances`, it continues to work, but new instances are created as Lakebase projects. See [Autoscaling by default](<../upgrade_to_autoscaling/_index.md>).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [1. Create a bundle configuration](<02_1_Create_a_bundle_configuration.md>)
3. [6. Clean up resources](<03_6_Clean_up_resources.md>)
4. [Manage project permissions](<04_Manage_project_permissions.md>)
