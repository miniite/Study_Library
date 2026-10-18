---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/microsoft_365/02_Configure_Microsoft_365_for_ingest"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft 365 audit logs - Configure Microsoft 365 for ingestion

[← Prerequisites + Known limitations](<01_Prerequisites_Known_limitations.md>) · [Connector and Lakewatch schemas →](<03_Connector_and_Lakewatch_schemas.md>) · section 2/7 of [Microsoft 365 audit logs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Lakewatch provides an API connector to ingest audit logs from Microsoft 365.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you register an application in the Azure portal to enable authentication from Databricks.

### Register the application

1. Go to the [Azure portal](https://portal.azure.com/) and search for **Microsoft Entra ID**.
2. In the left pane, go to **Manage > App registrations**, and click **New registration**.
3. On the **Register an application** page:
   1. Enter a user-facing display name for your application.
   2. In **Supported account types**, select **Single tenant only - <your tenant name>**.
   3. Leave **Redirect URI** blank.
   4. Click **Register**.

### Create a client secret

1. In the left pane of the registered application page, go to **Manage > Certificates & secrets**, and click **New client secret**.
2. In the pane that opens, enter a description for the secret, select **24 months** for **Expires**, and click **Add**.
3. Note the credential **Value**, not the **Secret ID**. You use this value in the next step.

### Configure API permissions

1. Add delegated permissions:
   1. In the left pane, go to **Manage > API permissions**, and click **Add a permission**.
   2. In the **Request API permissions** pane, click **Office 365 Management APIs**.
   3. Click **Delegated permissions**.
   4. Select `ActivityFeed.Read`, `ActivityFeed.ReadDlp`, and `ServiceHealth.Read`.
   5. Click **Add permissions**.
2. Repeat the permission steps for application permissions:
   1. Click **Add a permission**.
   2. In the **Request API permissions** pane, click **Office 365 Management APIs**.
   3. Click **Application permissions**.
   4. Select `ActivityFeed.Read`, `ActivityFeed.ReadDlp`, and `ServiceHealth.Read`.
   5. Click **Add permissions**.
3. On the **API permissions** page, click **Grant admin consent for <your organization>**, next to **Add a permission**, and click **Yes** in the confirmation popup.

### Copy the application IDs

1. In the left pane, go to **Overview**.
2. Note down the **Application (client) ID** and **Directory (tenant) ID**; you'll use these in the next step.

Tip

When creating a connection through the Lakewatch UI, you need the **Client ID**, **Client Secret**, and **Tenant ID** gathered above.

## Next steps

After completing the configuration above, create a datasource with the Microsoft 365 connector in the Lakewatch UI. See [API connectors](<../api_connectors.md>) for instructions.

---
