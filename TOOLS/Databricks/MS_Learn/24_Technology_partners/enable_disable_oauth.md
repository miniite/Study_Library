---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/enable_disable_oauth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/enable-disable-oauth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable or disable partner OAuth applications

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/enable-disable-oauth)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable or disable OAuth applications that allow you to use SSO to authenticate to Azure Databricks from partner solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/enable-disable-oauth](https://learn.microsoft.com/en-us/azure/databricks/integrations/enable-disable-oauth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to enable and disable partner OAuth applications for your Azure Databricks account.

dbt Core, Power BI, Tableau Desktop, and Tableau Cloud OAuth applications are enabled by default for your account.

Note

Updates to OAuth applications can take 30 minutes to process.

## Enable custom OAuth applications using the Azure Databricks UI

You can use the Azure Databricks UI to enable additional custom OAuth applications.

To enable a custom OAuth application in the UI, do the following:

1. Log in to the [account console](https://accounts.azuredatabricks.net) and click the **Settings** icon in the sidebar.
2. On the **App connections** tab, click **Add connection**.
3. Enter the following details:

   1. A name for your connection.
   2. The redirect URLs for your OAuth connection.
   3. For **Access scopes**, the scopes determine which APIs the application should have access to.

      - For BI applications, the **SQL** scope is required to allow the connected app to access Databricks SQL APIs.
      - For applications that need to access Databricks APIs for purposes other than querying, the **All APIs** scope is required.

      The following scopes are automatically allowed:

      - `openid`, `email`, `profile`: Required to generate the ID token.
      - `offline_access`: Required to generate refresh tokens.

      If you don't want to allow these scopes for the application, you can manage fine-grained scopes by using the [POST /api/2.0/accounts/{account\_id}/oauth2/custom-app-integrations](https://docs.databricks.com/api/account/customappintegration/create) API to create your custom application.
   4. The access token time-to-live (TTL) in minutes. Default: `60`.
   5. The refresh token time-to-live (TTL) in minutes. Default: `10080`.
   6. Whether to generate a client secret. This is required for non-public (confidential) clients.

      The **Connection created** dialog box displays your connection's client ID and client secret, if applicable.
4. If you selected **Generate a client secret**, copy and securely store the client secret. You can't retrieve the client secret later.

You can edit the redirect URL, token TTL, and refresh token TTL for existing custom OAuth applications in the UI by clicking the application name on the **Settings** > **App connections** page in the account console. You can also view your existing published OAuth applications (dbt Core, Power BI, Tableau) in the UI.

You can disable both published and custom OAuth applications in the UI by clicking the application name or the kebab menu next to the application name, and then clicking **Remove**.

Note

Disabling an application breaks the application connection, so use caution when disabling OAuth applications. If you disable a published OAuth application in the UI, it can't be re-enabled in the UI. To re-enable a published application, see [Re-enable dbt Core, Power BI, Tableau Desktop, or Tableau Cloud OAuth application using the CLI](#re-enable).

Note

You can only configure additional OAuth security features (such as single-use refresh tokens) through the API. See [Single-use refresh tokens](<single_use_tokens.md>) to enable single-use refresh tokens for enhanced security.

## Enable or disable apps using the Databricks CLI

This section describes how to use the Databricks CLI to disable the partner OAuth applications that are enabled by default for your account, and how to re-enable them after they've been disabled. It also describes how to enable and disable Tableau Server, which is not enabled by default.

### Prerequisites

Before you enable or disable partner OAuth application integrations using the Databricks CLI, do the following:

- [Install the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) and [set up authentication between the Databricks CLI and your Databricks account](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication).
- To disable or modify an existing OAuth application, locate the integration ID.

  - For dbt Core, Power BI, Tableau Desktop, or Tableau Cloud run the following command:

    ```
    databricks account published-app-integration list
    ```
  - For custom applications, like Tableau Server, run the following command:

    ```
    databricks account custom-app-integration list
    ```

  The unique integration ID for each OAuth application is returned.

### Disable dbt Core, Power BI, Tableau Desktop, or Tableau Cloud OAuth application using the CLI

To disable a dbt Core, Power BI, Tableau Desktop, or Tableau Cloud OAuth application, run the following command, replacing `<integration-id>` with the integration ID of the OAuth application you want to delete:

```
databricks account published-app-integration delete <integration-id>
```

### Re-enable dbt Core, Power BI, Tableau Desktop, or Tableau Cloud OAuth application using the CLI

dbt Core, Power BI, Tableau Desktop, and Tableau Cloud are enabled as OAuth applications in your account by default. To re-enable one of these OAuth applications after it's been disabled, run the following command, replacing `<application-id>` with `databricks-dbt-adapter`, `power-bi`, `tableau-desktop` or `7de584d0-b7ad-4850-b915-be7de7d58711` (Tableau Cloud):

```
databricks account published-app-integration create <application-id>
```

The unique integration ID for the OAuth application is returned.

### Enable custom OAuth applications using the CLI

dbt Core, Power BI, Tableau Desktop, and Tableau Cloud OAuth applications are enabled by default for your account. You can use the Databricks CLI to enable additional custom OAuth applications.

For steps to enable a custom Tableau Server OAuth application, see [Configure Azure Databricks sign-on from Tableau Server](<configure_oauth_tableau.md>). For generic steps to enable any custom OAuth application using the CLI, see the following:

1. Run the `custom-app-integration create` command. The following example creates a non-public (confidential) application:

   ```
   databricks account custom-app-integration create --confidential --json '{"name":"<name>", "redirect_urls":["<redirect-url>"], "scopes":[<scopes>]}'
   ```

   - Replace `<name>` with a name for your custom OAuth application.
   - Replace `<redirect-url>` with the redirect URLs for your application.
   - Replace `<scopes>` with the list of scopes you want to allow for the application.
     - For BI applications, the `sql` scope is required to allow the connected app to access Databricks SQL APIs.
     - For applications that need to access Databricks APIs for purposes other than SQL, the `all-apis` scope is required.
     - The `openid`, `email`, and `profile` scopes are required to generate the ID token.
     - The `offline_access` scope is required to generate refresh tokens.

   For more information about supported values, see [POST /api/2.0/accounts/{account\_id}/oauth2/custom-app-integrations](https://docs.databricks.com/api/account/customappintegration/create) in the REST API reference.

   A client ID is generated. For non-public (confidential) applications, a client secret is also generated. The following output is returned:

   ```
   {"integration_id":"<integration-id>","client_id":"<client-id>","client_secret":"<client-secret>"}
   ```

   Note

   Enabling an OAuth application can take 30 minutes to process.
2. Securely store the client secret, if applicable.

   Important

   You can't retrieve the client secret later.

### Disable custom OAuth applications using the CLI

To disable an existing custom OAuth application, like Tableau Server, run the following command, replacing `<integration-id>` with the integration ID of the OAuth application you want to disable:

```
databricks account custom-app-integration delete <integration-id>
```
