---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_with_bundles/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Lakebase with Declarative Automation Bundles - Prerequisites

[← overview](<_index.md>) · [1. Create a bundle configuration →](<02_1_Create_a_bundle_configuration.md>) · section 1/4 of [Manage Lakebase with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Get started with Declarative Automation Bundles to create Lakebase projects, branches, and endpoints, and learn how to manage them using infrastructure as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you need:

- Databricks CLI version 0.287.0 or above. To check your installed version, run `databricks -v`. To install the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install). `postgres_catalogs` and `postgres_synced_tables` resources require Databricks CLI version 1.0.0 or above.
- Authentication configured for your Azure Databricks workspace. This guide uses OAuth user-to-machine (U2M) authentication. See [Configure access to your workspace](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/tutorial#auth) in the Databricks CLI tutorial.
- CAN MANAGE permission on Lakebase projects. See [Manage project permissions](<../manage_project_permissions/_index.md>).

## Resource hierarchy

Lakebase resources follow a parent-child hierarchy: you create parent resources before children. For the full resource model (projects, branches, computes, databases, and more), see [Projects](<../projects_f51e42.md>).

**Order of operations for this guide:** Project → Branch → Endpoint
