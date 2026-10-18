---
id: "TOOLS/Databricks/MS_Learn/19_Apps/auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure authorization in a Databricks app

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks Apps uses OAuth 2.0 to authorize access through a service principal (app authorization) or the scopes of the signed-in user (user authorization).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks Apps authorization model is based on OAuth 2.0 and combines the permissions assigned to the app with those of the user accessing it. Because apps access data and services within a workspace, they must use authentication and authorization that enforce data access controls and respect user permissions.

To support this framework, Databricks Apps uses two complementary identity models:

- **[App authorization](#app-authorization)** gives the app its own identity with a consistent set of permissions.
- **[User authorization](#user-authorization)** allows the app to use the identity and permissions of the user interacting with it.

## Sections (read in order)

1. [App authorization](<01_App_authorization.md>)
2. [User authorization](<02_User_authorization.md>)
3. [Authentication methods](<03_Authentication_methods.md>)
