---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_computes/06_Create_and_manage_computes_Restart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage computes - Create and manage computes - Restart a compute

[← Create and manage computes - Disable or enable a compute](<05_Create_and_manage_computes_Disable.md>) · [Additional resources →](<07_Additional_resources.md>) · section 6/7 of [Manage computes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Configure and manage compute resources for Lakebase Postgres projects including sizing, scaling, and performance optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Restart a compute to apply updates, resolve performance issues, or pick up configuration changes.

To restart a compute:

1. Go to your branch's **Computes** tab in the Lakebase App.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu for the compute, select **Restart**, and confirm the operation.

Important

Restarting a compute interrupts any active connections. Configure your applications to reconnect automatically to avoid prolonged interruptions.
