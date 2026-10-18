---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_m2m/02_Authenticate_as_a_service_principa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize service principal access to Azure Databricks with OAuth - Authenticate as a service principal using OAuth OBO

[← Ways to authorize a service principal](<01_Ways_to_authorize_a_service_princi.md>) · [Authorize with OAuth M2M using a client ID and secret - Step 1: Create an OAuth secret →](<03_Authorize_with_OAuth_M2M_using_a_c.md>) · section 2/6 of [Authorize service principal access to Azure Databricks with OAuth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to set up OAuth authentication and authorization for Databricks on your cloud account with a Databricks service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **U2M For Service Principal** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

OAuth on-behalf-of (OBO) lets an OAuth client, such as the Databricks CLI, act with a delegated identity. With OBO, when you authorize a client through the standard user-to-machine (U2M) OAuth flow, you can delegate a service principal that you manage instead of your own user identity.

### Requirements

- You have the **Service Principal Manager** role on the service principal that you want to authenticate as. If you created the service principal, you have this role automatically. See [Roles for managing service principals](<../../25_Administration/service_principal_acl/_index.md>).
- A workspace admin has turned on **U2M For Service Principal** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

### Authenticate as the service principal

1. Initiate the standard U2M flow. The following example uses the Databricks CLI:

   ```
   databricks auth login --host <workspace-url>
   ```
2. A browser window opens for authorization. From the dropdown, select the service principal to authenticate as, then authorize the application.
3. The OAuth token is issued with the service principal's identity. The `sub` claim in the token corresponds to the selected service principal. To view the token, run:

   ```
   databricks auth token --host <workspace-url>
   ```

This flow works with any application that supports standard U2M authentication. For the complete steps, see [Automatic authorization with unified authentication](<../oauth_u2m/_index.md>) or [Manually generate OAuth U2M access tokens](<../oauth_u2m/_index.md>).
