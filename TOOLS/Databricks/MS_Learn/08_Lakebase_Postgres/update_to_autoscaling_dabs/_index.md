---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_dabs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your bundle to use Autoscaling resources

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs)

<!-- explainer:start -->
> **From Microsoft Learn** - Update an existing Databricks Asset Bundle from Lakebase Provisioned to Lakebase Autoscaling resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This guide walks you through updating an existing Azure Databricks Asset Bundle (DAB). The update converts a Lakebase Provisioned setup (a `database_instances` resource, optionally with a child instance, catalogs, and synced tables) to Lakebase Autoscaling resources (`postgres_projects`, `postgres_branches`, `postgres_endpoints`, and optionally `postgres_catalogs` and `postgres_synced_tables`).

## Sections (read in order)

1. [When this applies](<01_When_this_applies.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Step 1: Starting state (Provisioned)](<03_Step_1_Starting_state_Provisioned.md>)
4. [Step 2 (Deploy 1): Adopt the Autoscaling resources](<04_Step_2_Deploy_1_Adopt_the_Autoscal.md>)
5. [Step 3 (Deploy 2): Remove the Provisioned resources from bundle state](<05_Step_3_Deploy_2_Remove_the_Provisi.md>)
6. [What's possible after updating your bundle](<06_What_s_possible_after_updating_you.md>)
