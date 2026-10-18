---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_apps_manual_api"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect external app to Lakebase using API

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect external applications to Lakebase using REST API without SDK for languages like Node.js, Ruby, PHP
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This guide shows how to connect external applications to Lakebase using direct REST API calls. Use this approach when a Databricks SDK is not available for your language (Node.js, Ruby, PHP, Elixir, Rust, etc.).

If your language has SDK support (Python, Java, or Go), use [Connect external app to Lakebase using SDK](<../external_apps_connect/_index.md>) instead for simpler token management.

You make two API calls to obtain database credentials with OAuth token rotation. Examples are provided for curl and Node.js.

Note

**Two-step authentication:** This approach requires two API calls for each database credential: (1) exchange Service Principal secret for workspace OAuth token, (2) exchange OAuth token for database credential. Both tokens expire after 60 minutes. The SDK handles step 1 automatically.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Add connection code](<02_Add_connection_code.md>)
3. [Troubleshooting](<03_Troubleshooting.md>)
