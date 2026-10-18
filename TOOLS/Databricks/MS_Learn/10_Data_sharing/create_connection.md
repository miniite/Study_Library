---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/create-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage the SAP Business Data Cloud (BDC) connector

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/create-connection)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up an SAP Business Data Cloud (BDC) connection on OpenSharing for OpenSharing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/create-connection](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/create-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to set up an SAP Business Data Cloud (BDC) connection on Azure Databricks for OpenSharing. This connection is necessary for sharing with and receiving shares from an SAP BDC account.

## Requirements

- You must be a workspace admin.
- You must have the `CREATE PROVIDER` and `CREATE RECIPIENT` privileges.
- Your Azure Databricks workspace is enabled for Unity Catalog. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).
- You have enabled OpenSharing on your metastore and granted users to create and manage shares and recipients. See [Set up OpenSharing for your account (for providers)](<set_up.md>).

## Create an SAP BDC connection on Azure Databricks

You must create an SAP BDC connection before granting data access to, or receiving data from, an SAP BDC account. The user who creates the SAP BDC connection becomes its owner. Upon creation, two objects are automatically created and correspond to the SAP BDC account:

- Provider object
- Recipient object

To create a connection, you must first send a Azure Databricks connection identifier to an SAP BDC admin. The SAP BDC admin then uses the connection identifier to generate a connection link on SAP BDC. With the connection link, you finish creating the SAP BDC connection on Azure Databricks.

### Step 1: Obtain a connection identifier for an SAP BDC admin

1. From the Azure Databricks sidebar, click **Data Ingestion**.
2. Select the SAP Business Data Cloud tile.
3. Click **Connection Identifier**.
4. Share the partner identifier information with your SAP BDC admin.
5. Ask your SAP BDC admin to set up a Azure Databricks connection on SAP BDC using the provided identifier information. See [the SAP BDC documentation](https://help.sap.com/docs/business-data-cloud/administering-sap-business-data-cloud/provision-sap-business-data-cloud-connector-for-supported-external-systems).

### Step 2: Create an SAP BDC connection

1. After your SAP BDC admin sends you the Azure Databricks connection for your identifier, click **Connect to SAP BDC**.
2. In **Connection link from SAP BDC**, copy the invitation link sent from your SAP BDC admin.
3. Click **Connect**.
4. After the connection is established, the SAP BDC account is automatically added as a share provider and recipient. You can access shares granted by an SAP BDC admin on Azure Databricks and openshare Azure Databricks assets to SAP BDC.
5. Click **View provider** to see all data products received from the SAP BDC account. Or click **View recipient** to see all data assets you have shared with the SAP BDC account.

After you mount a share received from SAP BDC to a Unity Catalog catalog, SAP semantic metadata (table and column comments, primary keys, foreign keys, and governance tags) syncs automatically into Unity Catalog. For details, see [SAP BDC semantic metadata](<semantic_metadata.md>).

## Update connection owner

You must be the connection owner or a metastore admin to update the owner of a connection.

Note

The owner of the connection must be an individual user. You cannot transfer connection ownership to a group or a service principal.

To change the owner of a connection, do the following:

1. From the Azure Databricks sidebar, click **Data Ingestion**.
2. Select the SAP Business Data Cloud tile.
3. Find the connection you want to update and click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>).
4. Select **Edit owner**.

## Delete a connection

After the connection is deleted, the Databricks workspace loses access to all data products shared by the SAP BDC admin and the SAP BDC recipient loses access to shares.

You must be the owner of the connection.

### Step 1: Clean up shared assets

Unmount any shares received from SAP BDC from catalogs. The owner of the catalog must do this. See [Unmount a share](<read_data_databricks/_index.md>).

If mounted catalogs still exist, you cannot delete the connection.

### Step 2: Delete the SAP BDC connection

After unmounting all shared assets, do the following to delete an SAP BDC connection:

1. From the Azure Databricks sidebar, click **Data Ingestion**.
2. Select the SAP Business Data Cloud tile.
3. Find the connection you want to update and click ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>).
4. Select **Delete connection**.

## Limitations

- There is a limit of five connections per metastore.

## Additional resources

- To read SAP BDC data in Azure Databricks, create a catalog from the SAP BDC provider share. See [Create a catalog from a share](<read_data_databricks/_index.md>)
- [Grant SAP Business Data Cloud (BDC) recipients access to OpenSharing data shares](<share_to_sap.md>)
- [SAP BDC semantic metadata](<semantic_metadata.md>)
- [Usage data shared with SAP](<sap_bdc.md#shared-data>)
