---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_dabs/01_When_this_applies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your bundle to use Autoscaling resources - When this applies

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/6 of [Update your bundle to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Update an existing Databricks Asset Bundle from Lakebase Provisioned to Lakebase Autoscaling resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your Lakebase database already runs on the Autoscaling platform. As of March 12, 2026, the Database instance API creates new Lakebase instances as Autoscaling projects. Your bundle is the only part that still references them using `database_instances`. Starting June 2026, Azure Databricks automatically upgrades existing Provisioned instances to Autoscaling. In both cases, the bundle update steps are the same.

## How the update works

The update is in-place. Azure Databricks doesn't move or copy your data. The bundle stops tracking the Provisioned resources and starts managing the same underlying database through the Autoscaling resources. This unlocks features like scale-to-zero and branching.

The change takes two `databricks bundle deploy` calls, with `databricks bundle deployment bind` and `unbind` commands between them to manage the bundle state transition.

For the conceptual differences between Provisioned and Autoscaling, see [Upgrade to Autoscaling](<../upgrade_to_autoscaling/_index.md>). This page covers only the bundle configuration update.
