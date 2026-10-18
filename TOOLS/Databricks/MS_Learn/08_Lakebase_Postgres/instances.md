---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/instances"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/instances/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Provisioned

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/instances/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakebase Provisioned was the original version of Lakebase. All Provisioned instances have been upgraded to the Lakebase Autoscaling platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/instances/](https://learn.microsoft.com/en-us/azure/databricks/oltp/instances/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase Provisioned was the original version of Lakebase. It used fixed-size provisioned compute that you scaled manually.

All Lakebase Provisioned instances have been upgraded to the Lakebase Autoscaling platform, now known simply as Lakebase. Lakebase adds autoscaling compute, scale-to-zero, branching, and instant restore. See [Lakebase](<projects.md>).

Note

The Lakebase Provisioned UI remains available until September 1, 2026. After that date, manage your instances from the Lakebase UI.

## What happened to Provisioned instances

All existing Provisioned instances were upgraded to the Autoscaling platform, completed in July 2026. The upgrade preserved your data, connection strings, API calls, and Asset Bundle and Terraform configurations. To learn what changed and what actions, if any, you need to take, see the following guides:

| Guide | Description |
| --- | --- |
| [Upgrade to Autoscaling](<upgrade_to_autoscaling/_index.md>) | How existing Provisioned instances were upgraded to the Autoscaling platform, what changed, and what actions to take. |
| [Update Terraform configurations](<update_to_autoscaling_terraform/_index.md>) | Update Terraform configurations that manage an instance after it is upgraded to Autoscaling. |
| [Update Asset Bundle configurations](<update_to_autoscaling_dabs/_index.md>) | Update Databricks Asset Bundle configurations that manage an instance after it is upgraded to Autoscaling. |

## Compatible interfaces for existing instances

The following Provisioned interfaces continue to work for existing instances after the upgrade:

- [Database instance API](https://docs.databricks.com/api/database/v1/database-instance)
- Databricks CLI (`databricks database`)
- Python, Java, and Go SDKs
- Databricks Asset Bundles (`database_instances`)
- Terraform (`databricks_database_instance`)

After the upgrade, you can manage the same instances with the current Lakebase interfaces, including the [Postgres API](https://docs.databricks.com/api/postgres/v1/postgres), the Databricks CLI, and the Lakebase UI. For details, see the upgrade guides above.
