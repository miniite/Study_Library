---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_cloud/01_Connect_to_dbt_Cloud_using_Partner"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to dbt Cloud - Connect to dbt Cloud using Partner Connect

[← overview](<_index.md>) · [Connect to dbt Cloud manually →](<02_Connect_to_dbt_Cloud_manually.md>) · section 1/9 of [Connect to dbt Cloud](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to connect your Azure Databricks workspace to dbt Cloud, a hosted service that helps data analysts and engineers productionize dbt deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to connect a Databricks SQL warehouse to dbt Cloud using Partner Connect, then give dbt Cloud read access to your data.

### Differences between standard connections and dbt Cloud

To connect to dbt Cloud using Partner Connect, you follow the steps in [Connect to data prep partners using Partner Connect](<../prep.md>). The dbt Cloud connection is different from standard data preparation and transformation connections in the following ways:

- In addition to a service principal and a personal access token, Partner Connect creates a SQL warehouse (formerly SQL endpoint) named **DBT\_CLOUD\_ENDPOINT** by default.

### Steps to connect

To connect to dbt Cloud using Partner Connect, do the following:

1. [Connect to data prep partners using Partner Connect](<../prep.md>).
2. After you connect to dbt Cloud, your dbt Cloud dashboard appears. To explore your dbt Cloud project, in the menu bar, next to the dbt logo, select your dbt account name from the first drop-down if it is not displayed, and then select the **Databricks Partner Connect Trial** project from the second drop-down menu if it is not displayed.

   Tip

   To view your project's settings, click the “three stripes” or “hamburger” menu, click **Account Settings > Projects**, and click the name of the project. To view the connection settings, click the link next to **Connection**. To change any settings, click **Edit**.

   To view the Azure Databricks personal access token information for this project, click the “person” icon on the menu bar, click **Profile > Credentials > Databricks Partner Connect Trial**, and click the name of the project. To make a change, click **Edit**.

### Steps to give dbt Cloud read access to your data

Partner Connect gives create-only permission to the **DBT\_CLOUD\_USER** service principal only on the default catalog. Follow these steps in your Azure Databricks workspace to give the **DBT\_CLOUD\_USER** service principal read access to the data that you choose.

Warning

You can adapt these steps to give dbt Cloud additional access across catalogs, databases, and tables within your workspace. However, as a security best practice, Databricks strongly recommends that you give access only to the individual tables that you need the **DBT\_CLOUD\_USER** service principal to work with and only read access to those tables.

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. Select the SQL warehouse (**DBT\_CLOUD\_ENDPOINT**) in the drop-down list at the top right.

   ![Select warehouse](<../../_media/select_endpoint_ed01a1_34ffd4.png>)

   1. Under **Catalog Explorer**, select the catalog that contains the database for your table.
   2. Select the database that contains your table.
   3. Select your table.

   Tip

   If you do not see your catalog, database, or table listed, enter any portion of the name in the **Select Catalog**, **Select Database**, or **Filter tables** boxes, respectively, to narrow down the list.

   ![Filter tables](<../../_media/filter_tables_4b988a_0546a7.png>)
3. Click **Permissions**.
4. Click **Grant**.
5. For **Type to add multiple users or groups**, select **DBT\_CLOUD\_USER**. This is the Azure Databricks service principal that Partner Connect created for you in the previous section.

   Tip

   If you do not see **DBT\_CLOUD\_USER**, begin typing `DBT_CLOUD_USER` in the **Type to add multiple users or groups** box until it appears in the list, and then select it.
6. Grant read access only by selecting `SELECT` and `READ METADATA`.
7. Click **OK**.

Repeat steps 4-9 for each additional table that you want to give dbt Cloud read access to.

### Troubleshoot the dbt Cloud connection

If someone deletes the project in dbt Cloud for this account, and you the click the **dbt** tile, an error message appears, stating that the project cannot be found. To fix this, click **Delete connection**, and then start from the beginning of this procedure to create the connection again.
