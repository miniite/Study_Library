---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/service/02_Publish_Azure_Databricks_tables_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Publish to the Power BI service from Azure Databricks - Publish Azure Databricks tables to a Power BI semantic model

[← Requirements](<01_Requirements.md>) · [Manually connect to Azure Databricks as a data source →](<03_Manually_connect_to_Azure_Databric.md>) · section 2/6 of [Publish to the Power BI service from Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Publish Azure Databricks tables and schemas to Power BI semantic models from the Azure Databricks UI, or manually connect to Azure Databricks as a Power BI data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When using Azure Databricks as a data source with the Power BI service, you can create Power BI semantic models from tables or schemas directly from the Databricks UI.

1. Sign in to your Databricks workspace and click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar to open Catalog Explorer.
2. Select an SQL warehouse compute resource from the drop-down list at the top left, under the **Catalog** label.
3. Open a catalog and select the schema or tables to be published. Do not select from a hive metastore or the samples catalog.
4. On the upper right, click **Use with BI tools** for a schema or **Open in a dashboard** for a table.
5. Select **Publish to Power BI workspace**.
6. In the **Connect to partner** dialog, click **Connect to Microsoft Entra ID** to authenticate.

   - Databricks requires the following permissions to be granted to the registered Entra ID app, **Databricks Dataset Publishing Integration**:

     - `Content.Create`
     - `Dataset.ReadWrite.All`
     - `Workspace.Read.All`

       ![Entra ID App](<../../_media/entra_id_app_58d3c8_a49c65.png>)

     For more information, see [Microsoft Entra Permissions](https://learn.microsoft.com/en-us/power-bi/developer/embedded/change-permissions).
   - If you can't accept these permissions, your organization might require Entra Admin approval for these permissions. See [Review admin consent requests](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/review-admin-consent-requests) for instructions.
   - If there is a "Need admin approval" message, your Power BI Global admin might need to turn on Admin consent requests before you can proceed. See [Grant permissions when Admin consent is disabled](#disabled-admin-consent).
7. In the **Power BI workspaces** field, select the Power BI workspace.
8. In **Dataset Mode**, select either DirectQuery or Import.
9. In **Authentication Method in Power BI**, select **OAuth** or **PAT (Personal Access Token)**.

   Databricks recommends using OAuth since it allows for fine-grained access control and user-level auditing. OAuth credentials might need to be configured on the Power BI semantic model settings page under **Data source credentials**. If you select Personal Access Token (PAT), a PAT is created on your behalf to allow Power BI to access the semantic model.

   Single-use refresh tokens are enabled by default for user-to-machine (U2M) OAuth. To configure these settings, see [Single-use refresh tokens](<../single_use_tokens.md>).

   If you want to authenticate using M2M OAuth, you can configure this on the Power BI service after publishing. See [Set up M2M OAuth](#m2m).
10. In **Dataset Name**, select **Publish as a new data set** or **Use an existing data set**.

    When you choose **Use an existing dataset**, the following is true:

    - If the semantic model exists, it is not overwritten. Updates only append new records in a given schema.
      - If the selected table is not part of the existing semantic model, it's added.
      - If the table was already in your semantic model and new columns were added after the last update, those columns are automatically added.
      - You can choose a different storage model for the new table to create a [composite semantic model](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-composite-models).

    If you have an existing semantic model that you want update while you keep existing data connections in place, choose **Use an existing dataset**. If you want to create a new one with a new semantic model, choose **Publish as new data set**.
11. Click **Publish to Power BI**.
12. It might take 10 to 20 seconds for the semantic model to publish. When publishing is complete, click **Open Power BI** to open your Power BI semantic model in a new tab.
