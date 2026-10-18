---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/walkthrough_fivetran"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/walkthrough-fivetran"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Walkthrough: Connect to Fivetran using Partner Connect

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/walkthrough-fivetran)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect a Databricks SQL warehouse to Fivetran using Partner Connect and ingest sample Google Sheets data into your Azure Databricks workspace, step by step.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/walkthrough-fivetran](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/walkthrough-fivetran); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this walkthrough, you use Partner Connect to connect a Databricks SQL warehouse in your workspace to Fivetran and then use Fivetran to ingest sample data from Google Sheets into your workspace.

1. Make sure your Azure Databricks account, workspace, and the signed-in user all meet the [requirements](<partner_connect.md#requirements>) for Partner Connect.
2. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. In **Partner Connect integrations**, click **View all**.
4. Click the **Fivetran** tile.

   Note

   If the **Fivetran** tile has a check mark icon inside of it, this means one of your administrators has already used Partner Connect to connect Fivetran to your workspace. Contact that admin, who can add you to the Fivetran account that they created by using Partner Connect. After they add you, click the **Fivetran** tile.
5. If the **Connect to partner** dialog displays a **Next** button, click it.
6. For **Email**, enter the email address that you want Fivetran to use to create a 14-day trial Fivetran account for you, or enter the email address for your existing Fivetran account.
7. Click the button with the label **Connect to Fivetran** or **Sign in**.

   Important

   If an error displays stating that someone from your organization has already created an account with Fivetran, contact one of your organization's administrators and have them add you to your organization's Fivetran account. After they add you, click **Connect to Fivetran** or **Sign in** again.
8. A new tab opens in your web browser, which displays the Fivetran website.
9. Complete the on-screen instructions in Fivetran to create your 14-day trial Fivetran account, or to sign in to your existing Fivetran account.
10. Do one of the following:

    - If Fivetran just created your 14-day trial Fivetran account, continue with [Use a new 14-day trial Fivetran account](#new-fivetran-account).
    - If you signed in to your existing Fivetran account, skip ahead to [Use an existing Fivetran account](#existing-fivetran-account).

## Use a new 14-day trial Fivetran account

1. On the **Fivetran is modern ELT** page, click **Set up a connector**.
2. On the **Select your data source** page, click **Google Sheets**, and then click **Continue Setup**.
3. Follow the on-screen instructions in the **Setup Guide** in Fivetran to finish setting up the connector.
4. Click **Save & Test**.
5. After the test succeeds, click **Continue**.
6. Do one of the following:
   - If a **Google Sheets** connector page displays, skip ahead to [Ingest sample data](#ingest-sample-data).
   - If a **Select your data's destination** page displays, skip ahead to step 9 in [Use an existing Fivetran account](#existing-fivetran-account).

## Use an existing Fivetran account

To complete this series of steps, you get the connection details for an existing SQL warehouse in your workspace and then add those details to your Fivetran account.

- To get the connection details for an existing SQL warehouse, see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details). Specifically, you need the SQL warehouse's **Server Hostname** and **HTTP Path** field values.

  Note

  By default, the name of the SQL warehouse is **FIVETRAN\_ENDPOINT**.
- To create a SQL warehouse in your workspace, see [Create a SQL warehouse](<../18_Compute/create/_index.md>).

You must also generate an Azure Databricks [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement) or get a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).

Tip

If the **Fivetran** tile in Partner Connect has a check mark icon inside of it, you can get the connection details for the connected SQL warehouse by clicking the tile and then expanding **Connection details**. Note however that the **Personal access token** here is hidden; you must [create a replacement personal access token](<partner_connect.md#how-to-create-token>) and enter that new token instead when Fivetran asks you for it.

1. In your **Dashboard** page in Fivetran, click the **Destinations** tab.

   Important

   If you sign in to your organization's Fivetran account, a **Choose Destination** page may display, listing one or more existing destination entries with the Databricks logo. *These entries might contain connection details for SQL warehouses in workspaces that are separate from yours.* If you still want to reuse one of these connections, and you trust the SQL warehouse and have access to it, choose that destination, click **Add Connector**, and then skip ahead to step 5. Otherwise, choose any available destination to get past this page.
2. Click **Add Destination**.
3. Enter a **Destination name** and click **Add**.
4. On the **Fivetran is modern ELT** page, click **Set up a connector**.
5. Click **Google Sheets**, and then click **Next**.
6. Follow the on-screen instructions in the **Setup Guide** in Fivetran to finish setting up the connector.
7. Click **Save & Test**.
8. After the test succeeds, click **Continue**.
9. On the **Select your data's destination** page, click **Databricks on Azure**.
10. Click **Continue Setup**.
11. Complete the on-screen instructions in Fivetran to enter the connection details for your SQL warehouse and your personal access token.

    Note

    By default, the name of the SQL warehouse is **FIVETRAN\_ENDPOINT**.
12. Click **Save & Test**.
13. After the test succeeds, click **Continue**.
14. Continue to ingest sample data.

## Ingest sample data

1. Click **Start Initial Sync**.
2. View the sample data in your workspace: after the sync succeeds, go to your Azure Databricks workspace.
3. In Databricks SQL, click **Queries**.
4. Click **Create Query**.
5. Choose the name of the SQL warehouse.
6. Enter a query, for example `SELECT * FROM google_sheets.my_sheet`.

   Note

   Your database and table name here are different. For the correct database and table name, see the details for the connector in Fivetran that you just created.
7. Click **Run**. The ingested data displays.

## Clean up

After you complete this walkthrough, you should clean up any related resources that you no longer plan to use.

### Delete the table

1. In Databricks SQL, click **Queries** on the sidebar.
2. Click **Create Query**.
3. Choose the name of the related SQL warehouse.
4. Enter a query, for example `DROP TABLE google_sheets.my_sheet`.

   Note

   Your database and table name here are different. For the correct database and table name, see the details for the related connector in Fivetran.

   This query only deletes the table. It does not delete your Google Sheet. You can manually delete your Google Sheet if you no longer plan to use it.
5. Click **Run**.

### Delete the SQL warehouse

Do one of the following:

- If you used Partner Connect to create the SQL warehouse:
  1. In Partner Connect, click the **Fivetran** tile with the check mark icon inside of it.
  2. Click **Delete connection**.
  3. Click **Delete**. The SQL warehouse and the related Azure Databricks service principal are deleted.
- If you used Databricks SQL to create the SQL warehouse:
  1. In Databricks SQL, click **SQL Warehouses** in the sidebar.
  2. Next to the warehouse, for **Actions**, click the ellipsis button.
  3. Click **Delete**.
  4. Confirm the deletion by clicking **Delete**.

### Delete the connection details

1. In your **Dashboard** page in Fivetran, click the **Destinations** tab. (If the **Dashboard** page is not displayed, go to <https://fivetran.com/login>.)
2. Next to the related destination entry with the Databricks logo, click the **X** icon.
3. Click **Remove Destination**.

## Additional resources

[Fivetran website](https://fivetran.com)
