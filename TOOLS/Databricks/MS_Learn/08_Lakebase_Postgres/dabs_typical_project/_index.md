---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/dabs_typical_project"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Typical Lakebase project setup with Declarative Automation Bundles

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project)

<!-- explainer:start -->
> **From Microsoft Learn** - A complete Databricks Asset Bundles example showing a typical Lakebase project with high availability, a continuous synced table, a Unity Catalog binding, and a Databricks App.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/dabs-typical-project); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Declarative Automation Bundles support for Lakebase is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page shows a complete Declarative Automation Bundles bundle for a production-ready Lakebase project with the most commonly used features:

- Protected production branch
- High availability (HA) read-write endpoint with readable secondaries
- Inline workspace-level `CAN_MANAGE` permission for a service principal
- Continuous synced table streaming from Unity Catalog
- Unity Catalog binding for the Lakebase database
- Databricks App connected to the Lakebase project

For a step-by-step introduction to Declarative Automation Bundles with Lakebase, see [Manage Lakebase with Declarative Automation Bundles](<../manage_with_bundles/_index.md>).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Complete bundle configuration](<02_Complete_bundle_configuration.md>)
3. [Additional resources](<03_Additional_resources.md>)
