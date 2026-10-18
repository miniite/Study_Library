---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/dabs_typical_project/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Typical Lakebase project setup with Declarative Automation Bundles - Prerequisites

[← overview](<_index.md>) · [Complete bundle configuration →](<02_Complete_bundle_configuration.md>) · section 1/3 of [Typical Lakebase project setup with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - A complete Databricks Asset Bundles example showing a typical Lakebase project with high availability, a continuous synced table, a Unity Catalog binding, and a Databricks App.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you need:

- Databricks CLI **v1.0.0 or later**. To check your version, run `databricks --version`. To install or upgrade, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- A Azure Databricks workspace with Lakebase enabled.
- A service principal configured for OAuth machine-to-machine (M2M) authentication. The bundle grants this principal workspace `CAN_MANAGE` permission on the project. See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>) and [Manage project permissions](<../manage_project_permissions/_index.md>).
- A Unity Catalog Delta table with Change Data Feed (CDF) enabled to use as the sync source. Remove the `postgres_synced_tables` and `postgres_catalogs` blocks if you don't need data sync.
