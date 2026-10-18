---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_apps_manual_api/03_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect external app to Lakebase using API - Troubleshooting

[← Add connection code](<02_Add_connection_code.md>) · [overview ↑](<_index.md>) · section 3/3 of [Connect external app to Lakebase using API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Connect external applications to Lakebase using REST API without SDK for languages like Node.js, Ruby, PHP
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Error | Fix |
| --- | --- |
| "invalid\_client" or "Missing client authentication" | Check `DATABRICKS_CLIENT_ID` and `DATABRICKS_CLIENT_SECRET` are correct. Use Basic auth (base64 encoded). |
| "API is disabled for users without workspace-access entitlement" | Enable "Workspace access" for the service principal ([prerequisites](<../external_apps_connect/_index.md>)). |
| "INVALID\_PARAMETER\_VALUE" / "Field 'endpoint' is required" | Ensure `endpoint` parameter is included in step 2 POST body with format `projects/<id>/branches/<id>/endpoints/<id>`. |
| "Role does not exist" or auth fails | Create OAuth role via SQL ([prerequisites](<../external_apps_connect/_index.md>)). |
| "Connection refused" or timeout | First connection after scale-to-zero may take longer. Implement retry logic. |
| Token expired / "password authentication failed" | Workspace and database tokens both expire after 60 minutes. Implement caching with expiry checks. |
