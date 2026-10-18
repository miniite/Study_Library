---
id: "TOOLS/Databricks/MS_Learn/19_Apps/connect_local/03_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an API Databricks app using token authentication - Troubleshooting

[← Specify OAuth scopes for user authorization](<02_Specify_OAuth_scopes_for_user_auth.md>) · [Additional resources →](<04_Additional_resources.md>) · section 3/4 of [Connect to an API Databricks app using token authentication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to connect to your Azure Databricks app APIs using token-based authentication from local machines, external applications, and other apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/connect-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you encounter issues when connecting to your app from a local machine, try these solutions.

### Authentication failures (401 errors)

Verify the following:

- Your token is valid (run `databricks auth token --profile my-env`)
- Your profile is correctly configured with `databricks auth login`
- The token hasn't expired
- Your token includes the required OAuth scopes. Your token's scopes must be a superset of the scopes configured for the app in [user authorization](<../auth/02_User_authorization.md#user-authorization>).

### Permission denied (403 errors)

Verify the following:

- You have `CAN USE` permission on the app
- Your token includes the required OAuth scopes. Insufficient scopes can cause 403 errors even with valid permissions.

### App not found (404 errors)

Verify the following:

- The ID and workspace URL are correct
- The app is deployed and running
- The endpoint path exists in the app

### Network connectivity issues

Verify the following:

- Your network allows outbound HTTPS connections
- The `*.databricksapps.com` domain is accessible from your network

In addition, check if your organization uses a proxy that requires configuration.
