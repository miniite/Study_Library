---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/google_workspace/02_Configure_Google_Workspace_for_ing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Google Workspace audit activity - Configure Google Workspace for ingestion

[← Prerequisites](<01_Prerequisites.md>) · [Connector and Lakewatch schemas →](<03_Connector_and_Lakewatch_schemas.md>) · section 2/3 of [Google Workspace audit activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Lakewatch provides an API connector to ingest audit activity from Google Workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a Google Cloud project, configure the OAuth consent screen, enable the Admin SDK API, and create OAuth client credentials. Use the resulting client ID and secret to create the Unity Catalog connection in Databricks. For more information, see [Enable Google Workspace APIs](https://developers.google.com/workspace/guides/enable-apis) and [Create access credentials](https://developers.google.com/workspace/guides/create-credentials).

### Create or select a Google Cloud project

1. Log in to the [Google Cloud console](https://console.cloud.google.com/).
2. At the top of the page, open the project picker. Select an existing project, or click **Create project** to create a new one.
3. If you create a project, enter a descriptive **Project name**, choose a **Location**, then click **Create**. It takes a few seconds to create the project.
4. In the left navigation menu, go to **Cloud overview > Dashboard**.
5. Confirm that the project you selected or created is shown at the top of the page. If it isn't, open the project picker and select it.

### Configure your Google Cloud app

1. In the top search bar, search for **OAuth consent screen** and select it.
2. On the **OAuth consent screen** page, click **Get started**.
3. On the **Branding** page, enter the following, then leave the remaining fields blank:
   - **App name**: A name for the app.
   - **User support email**: Your email address.
   - **Audience**: Select **Internal**.
   - **Developer contact information**: Your email address.
4. Click **Save and continue**.
5. On the **Data access** page, click **Add or remove scopes**.
6. In **Manually add scopes**, enter `https://www.googleapis.com/auth/admin.reports.audit.readonly`.
7. Click **Add to table**, then click **Update**.
8. Click **Save**.

### Enable the Admin SDK API

1. In the top search bar, search for **Admin SDK API** and select it.
2. On the **Admin SDK API** page, click **Enable**.

### Create OAuth credentials

1. In the top search bar, search for **API & Services** and select it.
2. In the left navigation menu, click **Credentials**.
3. Click **Create credentials**.
4. Select **OAuth client ID**.
5. For **Application type**, select **Web application**, then enter a **Name** for the client.
6. Under **Authorized redirect URIs**, click **Add URI**.
7. Enter `https://<workspace-url>/login/oauth/http.html`. Replace `<workspace-url>` with the Databricks workspace host name.
8. Click **Create**.
9. In the dialog, record the **Client ID** and **Client secret**. Use these values to create the Unity Catalog connection.

Tip

When you create a connection through the Lakewatch UI, enter the **Client ID** and **Client Secret** gathered above, then click **Sign in to Google** and grant the requested permission.

For more information, see the [Google Workspace source setup](https://docs.databricks.com/en/ingestion/lakeflow-connect/google-workspace-source-setup.html).

## Next steps

After completing the configuration above, create a datasource with the Google Workspace connector in the Lakewatch UI. See [API connectors](<../api_connectors.md>) for instructions.

---
