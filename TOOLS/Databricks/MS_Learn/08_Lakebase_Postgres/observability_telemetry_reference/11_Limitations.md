---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/11_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Limitations

[← Database metrics](<10_Database_metrics.md>) · [overview ↑](<_index.md>) · section 11/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Passwords are redacted as a statement is captured, so a captured `CREATE ROLE` reads `PASSWORD '***'`. Redaction depends on detecting the password in the statement, and a malformed statement can escape detection.

Azure Databricks recommends [OAuth roles](<../postgres_roles/_index.md>), which authenticate Azure Databricks identities with tokens and leave no password to type.

The following limitations apply:

- `COPY` operations are not captured in query plan history.
- A query executed inside a PL/pgSQL function or procedure isn't captured in query-level telemetry unless it also runs as a top-level statement. Postgres's own statement tracking only counts top-level statements by default.
- Branches and endpoints appear in telemetry and insights by internal ID (for example, `br-odd-mud-y2icrn1h`), not by a display name like "production." Cross-reference the ID in the Lakebase UI if you must confirm which branch or endpoint an insight or table row refers to.
- GUCs that enable telemetry capture might not propagate automatically to an existing compute. If telemetry doesn't appear after the preview is enabled, connect to the project and check:

  ```sql
  SHOW neon_monitor.log_capture_enabled;
  SHOW databricks.o11y_exporter_enabled;
  ```

  Both must return `on`. If either returns `off`, restart the compute endpoint.

## Legacy observability configurations

Before telemetry moved to system tables, you could create an observability configuration that captured telemetry to a catalog and schema in your own Unity Catalog and provided prebuilt dashboards. Existing configurations keep working, and their dashboards remain available. You can no longer create new observability configurations, and capture to system tables doesn't create dashboards.

## Next steps

- **[Detect issues with Insights](<../observability_ai_insights.md>)**: the agent that reviews this telemetry on a schedule.
- **[Investigate and fix issues with Genie](<../lakebase_genie.md>)**: ask questions about this telemetry in your own words.
- **[Lakebase system table reference](<../../25_Administration/lakebase.md>)**: where these tables sit among the other system tables.
