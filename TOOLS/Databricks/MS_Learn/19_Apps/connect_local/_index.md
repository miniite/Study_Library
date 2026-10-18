---
id: "TOOLS/Databricks/MS_Learn/19_Apps/connect_local"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an API Databricks app using token authentication

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect to your Azure Databricks app APIs using token-based authentication from local machines, external applications, and other apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can call a Databricks app that exposes an HTTP API (for example, a FastAPI or Gradio app) using OAuth 2.0 Bearer token authentication. This method works from your local development environment, external applications, and other Azure Databricks apps.

Note

This method applies only to apps that expose APIs or endpoints (accessible using `/api/` routes). For apps that provide only a user interface or background processing, you can't connect using token authentication.

## Sections (read in order)

1. [Requirements + Authentication methods](<01_Requirements_Authentication_method.md>)
2. [Specify OAuth scopes for user authorization](<02_Specify_OAuth_scopes_for_user_auth.md>)
3. [Troubleshooting](<03_Troubleshooting.md>)
4. [Additional resources](<04_Additional_resources.md>)
