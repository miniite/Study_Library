---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_u2m/03_Manage_your_OAuth_consent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize user access to Azure Databricks with OAuth - Manage your OAuth consent

[← Manually generate OAuth U2M access tokens](<02_Manually_generate_OAuth_U2M_access.md>) · [overview ↑](<_index.md>) · section 3/3 of [Authorize user access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to set up OAuth user account authorization for Azure Databricks APIs, SDKs, and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During the OAuth U2M authorization flow, your browser might display a consent screen asking you to approve the scopes requested by an application. You can view or revoke consent already granted.

To view or revoke consent, you need the application's integration ID. If the application is a Databricks app, get the ID from the `oauth2_app_client_id` field by calling the [Get an app](https://docs.databricks.com/api/workspace/apps/get) REST API. To configure scopes for Databricks Apps, see [Add scopes to an app](<../../19_Apps/auth/02_User_authorization.md#add-scopes-to-an-app>). For other applications, contact your account admin.

To view the scopes approved for an application:

```bash
curl --request GET \
  --header "Authorization: Bearer $OAUTH_TOKEN" \
  "https://<databricks-instance>/api/2.0/oauth-app-integrations/<app-integration-id>/user-consent/me"
```

To revoke consent you granted to an application:

```bash
curl --request DELETE \
  --header "Authorization: Bearer $OAUTH_TOKEN" \
  "https://<databricks-instance>/api/2.0/oauth-app-integrations/<app-integration-id>/user-consent/me"
```

Note

Revoking consent doesn't invalidate existing tokens. The application can still use existing refresh tokens to obtain new access tokens until those tokens expire. After expiration, the application can't initiate a new authorization flow to obtain fresh tokens.

Replace the following:

- `<databricks-instance>`: Your `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`
- `<app-integration-id>`: The application integration ID
