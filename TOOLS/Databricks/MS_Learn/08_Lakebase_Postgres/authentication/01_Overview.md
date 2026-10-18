---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/authentication/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# About authentication - Overview

[← overview](<_index.md>) · [OAuth token authentication →](<02_OAuth_token_authentication.md>) · section 1/3 of [About authentication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to authenticate database connections using OAuth tokens or Postgres passwords, including token rotation and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase supports two authentication methods, each designed for different use cases:

**OAuth token authentication:** Uses Azure Databricks identities with time-limited OAuth tokens. Best for:

- Interactive sessions where you can refresh tokens
- Workspace-integrated workflows
- Applications that can implement [token rotation](#token-rotation)
- When you want authentication managed by Azure Databricks

**Native Postgres password authentication:** Uses traditional Postgres roles with passwords. Best for:

- Applications that cannot refresh credentials hourly
- Long-running processes
- Tools that don't support token rotation

Note

**Platform management vs database access**: This page focuses on database authentication (OAuth tokens and Postgres passwords for connecting to your database). For platform management authentication (creating projects, branches, computes), see [Project permissions](<../manage_project_permissions/_index.md>).

## Connection timeouts

All database connections are subject to the following limits regardless of authentication method:

- **24-hour idle timeout:** Connections with no activity for 24 hours are automatically closed.
- **3-day maximum connection life:** Connections that have been alive for more than 3 days may be closed regardless of activity.

Design your applications to handle connection timeouts gracefully by implementing connection retry logic with appropriate timeout settings.
