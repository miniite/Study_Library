---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/share_to_sap"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/share-to-sap"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Grant SAP Business Data Cloud (BDC) recipients access to OpenSharing data shares

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/share-to-sap)

<!-- explainer:start -->
> **From Microsoft Learn** - Grant an SAP Business Data Cloud (BDC) recipient access to your Databricks OpenSharing shares, then publish them by running a notebook with the SAP BDC SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/share-to-sap](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/share-to-sap); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Grant SAP Business Data Cloud (BDC) recipients access to your OpenSharing data shares directly from your Azure Databricks workspace. After you grant access, run a notebook that uses the SAP BDC SDK to describe each share in Core Schema Notation (CSN) so SAP BDC users can read it.

## Requirements

- A connection exists between your Azure Databricks workspace and the desired SAP BDC account. See [Create and manage the SAP Business Data Cloud (BDC) connector](<create_connection.md>).
- You have a share object with data assets to share with your SAP BDC recipient. See [Create shares for OpenSharing](<create_share/_index.md>).

  - Any data asset you share must have a primary key or identity column. You can add a primary key constraint before sharing the table or define a primary key in the CSN schema when sharing to SAP BDC.
- You meet one of the following requirements:

  - You are the share owner and have the `USE RECIPIENT` privilege.
  - You have the `USE RECIPIENT`, `USE SHARE`, and `SET SHARE PERMISSION` privileges.

## Share OpenSharing data shares with SAP BDC recipients

To share data assets with an SAP BDC recipient, do the following

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients**.
4. Select the desired SAP BDC recipient. This recipient is automatically created after the connection with SAP BDC is established.
5. Click **Grant share** in the upper-right corner.
6. Select which shares the SAP BDC recipient should have access to.
7. Click **Grant**.
8. Run the notebook that uses the [SAP BDC SDK](https://pypi.org/project/sap-bdc-connect-sdk/) to describe the share in Core Schema Notation so SAP BDC users can read it. To learn more about notebooks on Azure Databricks, see [Basic editing in Databricks notebooks](<../20_Notebooks/basic_editing/_index.md>).

   Note

   Re-initialize the `BdcConnectClient` before each call in the notebook. If you reuse the same client for more than one call, a `ValueError` is raised.

   #### Publish data share to SAP BDC notebook

   [Get notebook](https://docs.databricks.com/notebooks/source/publish-share-from-db-to-sap.html)

## Additional resources

- [Usage data shared with SAP](<sap_bdc.md#shared-data>)
- [SAP BDC documentation](https://help.sap.com/docs/business-data-cloud/administering-sap-business-data-cloud/provision-sap-business-data-cloud-connector-for-supported-external-systems)
