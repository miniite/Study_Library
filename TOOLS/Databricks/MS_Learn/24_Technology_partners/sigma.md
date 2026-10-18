---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/sigma"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/sigma"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Sigma

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/sigma)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Sigma.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/sigma](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/sigma); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sigma delivers cloud-scale analytics and business intelligence with the simplicity of a spreadsheet, complete with pivot tables and dashboards.

You can connect Databricks SQL warehouses (formerly Databricks SQL endpoints) to Sigma.

## Connect to Sigma using Partner Connect

To connect to Sigma using Partner Connect, do the following:

1. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. In **Partner Connect integrations**, click **View all**.
3. Click the partner tile.

   Note

   If the partner tile has a check mark icon inside it, an administrator has already used Partner Connect to connect the partner to your workspace. Skip to step 8. The partner uses the email address for your Azure Databricks account to prompt you to sign in to your existing partner account.
4. Select a catalog for Sigma to write to, then click **Next**.
5. If there are SQL warehouses in your workspace, select a SQL warehouse from the drop-down list. If your SQL warehouse is stopped, click **Start**.
6. If there are no SQL warehouses in your workspace, do the following:

   1. Click **Create warehouse**. A new tab opens in your browser that displays the **New SQL Warehouse** page in the Databricks SQL UI.
   2. Follow the steps in [Create a SQL warehouse](<../18_Compute/create/_index.md>).
   3. Return to the Partner Connect tab in your browser, then close the partner tile.
   4. Re-open the partner tile.
   5. Select the SQL warehouse you just created from the drop-down list.
7. Select a schema for Sigma to write to, then click **Add**. You can repeat this step to add multiple schemas.
8. Click **Next**.

   Partner Connect creates the following resources in your workspace:

   - An Azure Databricks [service principal](<../25_Administration/service_principals.md>) named **SIGMA\_USER**.
   - An Azure Databricks [personal access token](<../25_Administration/service_principals.md>) that is associated with the **SIGMA\_USER** service principal.

   Partner Connect also grants the following privileges to the **SIGMA\_USER** service principal:

   - (Unity Catalog)`USE CATALOG`: Required to interact with objects in the selected catalog.
   - (Unity Catalog)`CREATE SCHEMA`: Grants the ability to create objects in the schemas you selected.
   - (Hive metastore) `USAGE`: Required to grant privileges for the schemas you selected.
   - (Hive metastore) `CREATE`: Grants the ability to create objects in the schemas you selected.
   - **CAN\_USE**: Grants permissions to use the SQL warehouse you selected.

   The **Email** box displays the email address for your Azure Databricks account. The partner uses this email address to prompt you to either create a new partner account or sign in to your existing partner account.
9. Click **Connect to Sigma** or **Sign in**.

   A new tab opens in your web browser, which displays the partner website.
10. Complete the on-screen instructions on the partner website to create your trial partner account or sign in to your existing partner account.

## Connect to Sigma manually

To connect to Sigma manually, see [Connect to Databricks](https://help.sigmacomputing.com/hc/en-us/articles/6963295723411-Connect-to-Databricks) in the Sigma documentation.

## Next steps

See the Sigma documentation to learn how to create [datasets](https://help.sigmacomputing.com/hc/en-us/articles/4409226917011#h_01FJX6890SS09YJFDCKRP7C5TK) and [workbooks](https://help.sigmacomputing.com/hc/en-us/articles/1500010599982).

## Additional resources

See the following resources on the [Sigma website](https://www.sigmacomputing.com/):

- [Documentation](https://help.sigmacomputing.com/)
- [Support](mailto:support@sigmacomputing.com)
