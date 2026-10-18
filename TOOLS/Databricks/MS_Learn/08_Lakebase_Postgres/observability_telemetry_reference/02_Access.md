---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/02_Access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Access

[← Requirements + What gets captured](<01_Requirements_What_gets_captured.md>) · [Columns common to every table →](<03_Columns_common_to_every_table.md>) · section 2/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `system.lakebase` tables are governed by Unity Catalog. Users with both the account admin and metastore admin roles can read the telemetry and manage access to it. See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

Access applies at the schema level, so a user who can read `system.lakebase` sees telemetry for every project in the account.

### Masked statement text

Columns that hold statement text return `<REDACTED>` unless you are an account admin or a member of the `databricks_pii_access` account-level group. An account admin creates and manages that group. See [Create and manage the `databricks_pii_access` group](<../../25_Administration/manage_groups/_index.md>) and [Access masked statement text](<../../25_Administration/query_history/_index.md>).
