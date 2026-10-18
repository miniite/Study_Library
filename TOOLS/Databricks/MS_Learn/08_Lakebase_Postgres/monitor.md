---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/monitor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Observability

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/monitor)

<!-- explainer:start -->
> **From Microsoft Learn** - The tools for observing a Lakebase Postgres database: telemetry captured into system tables, the Insights agent, Genie, and built-in metrics and activity views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/monitor](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase gives you four ways to understand what a Postgres database is doing:

- **[Lakebase telemetry in system tables](#telemetry)** (Beta): query plans, session history, wait events, schema changes, and logs, captured automatically into the `system.lakebase` schema.
- **[Insights](#insights)** (Beta): a background agent that reviews that telemetry on a schedule and surfaces diagnosed issues.
- **[Genie](#genie)**: conversational help investigating a problem, reading the telemetry, and adjusting a project's configuration.
- **[Metrics and activity](#metrics-and-activity)**: built-in views of compute and Postgres metrics, running queries, recent query performance, and platform operations.

Metrics and activity views are available on every project. The two Beta features are turned on from the [Previews page](<../25_Administration/manage_previews.md>).

## Lakebase telemetry in system tables

![Insights and Genie both read Lakebase telemetry in system tables. Insights is proactive, reviewing telemetry on a configurable schedule or on demand and surfacing issues and early warnings without being asked. Genie is interactive, investigating a problem you describe in your own words and proposing a fix you confirm. Fix with Genie hands an insight from its detail page over to Genie.](<../_media/observability_landing_troubleshoot_21753_73647f.png>)

Lakebase continuously writes Postgres telemetry to the `system.lakebase` schema, giving you a queryable history of how your database behaves. These tables hold query plans, session history, wait events, schema-change history, database and compute health, and Postgres logs, and records are retained for 7 days.

Account admins and metastore admins can read these tables and manage access to them. Any user who's been granted access can query this telemetry the way they would any Unity Catalog table: from a notebook, a dashboard, or Genie. See [Lakebase telemetry in system tables](<observability_telemetry_reference/_index.md>) for the tables and their columns, and [Lakebase system table reference](<../25_Administration/lakebase.md>) for where they sit among the other system tables.

## Insights

[Insights](<observability_ai_insights.md>) reviews the captured telemetry and surfaces issues without being asked, each with a severity, the evidence behind it, and a recommended fix. It runs per project on a managed system identity, on a schedule you set in the project's settings or once on demand. Fixing what it finds usually continues in [Genie](#genie).

## Genie

[Genie](<lakebase_genie.md>) investigates a problem and proposes a fix you confirm. Use it on something you noticed yourself, or to resolve an issue Insights detected. It reads the captured telemetry for users who can access it, and it also helps you adjust a project's configuration.

## Metrics and activity

![The Lakebase Monitoring page showing live metrics and running queries](<../_media/metrics_dashboard_6842e9_7b2baa.png>)

Open a project's **Monitoring** page in the Lakebase App to see what your database is doing, scoped to the branch and compute you select. These views read your compute's metrics and Postgres's own statistics directly. Metrics graphs go back up to seven days, while the query views reset when a compute suspends.

| Tool | Description |
| --- | --- |
| [Metrics](<metrics/_index.md>) | Graphs of a compute's RAM, CPU, connections, database size, cache, and more, over a selected time period. |
| [Active queries](<active_queries.md>) | The queries running right now, from `pg_stat_activity`. Sort by duration to find long-running operations. |
| [Query performance](<query_performance.md>) | The top 100 recent queries by calls and execution time, from `pg_stat_statements`, grouped by normalized statement. |
| [System operations](<operations.md>) | A log of platform actions on the project: starting and suspending compute, creating branches, applying config. |
