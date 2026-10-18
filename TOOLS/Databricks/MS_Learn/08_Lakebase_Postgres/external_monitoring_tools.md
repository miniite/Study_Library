---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_monitoring_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-monitoring-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External monitoring tools

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-monitoring-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor your Lakebase Postgres database with external tools like pgAdmin and PgHero.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-monitoring-tools](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-monitoring-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor your Lakebase Postgres database using external tools that provide performance insights, query analysis, and operational visibility. These tools connect to your database using standard Postgres protocols and help you optimize database performance and troubleshoot issues.

## Available monitoring tools

| Tool | Description |
| --- | --- |
| [pgAdmin](<connect_pgadmin.md>) | Comprehensive graphical administration platform for PostgreSQL. Monitor real-time performance metrics, manage database objects, analyze queries, and view system statistics through a web-based interface. |
| [PgHero](<connect_pghero.md>) | Lightweight open-source performance monitoring tool focused on query optimization. Identify slow queries, detect missing indexes, analyze table statistics, and get actionable recommendations for improving database performance. |

Note

Lakebase Postgres doesn't currently support monitoring tools or platforms that require installing an agent on the Postgres host system. Use client-based tools that connect via standard Postgres protocols.

## Connection requirements

Both monitoring tools require:

- A Lakebase project with network connectivity
- A Postgres role with appropriate permissions
- Standard Postgres connection details (hostname, port, database name)

We recommend using **native Postgres password authentication** for monitoring tools. Native Postgres passwords don't expire hourly like OAuth tokens. For more information about authentication options, see [Authentication overview](<authentication/_index.md>).
