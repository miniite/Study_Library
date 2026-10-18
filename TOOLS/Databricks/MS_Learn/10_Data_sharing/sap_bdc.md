---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/sap_bdc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share data between SAP Business Data Cloud (BDC) and Azure Databricks

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to share between Azure Databricks and SAP Business Data Cloud (BDC).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sap-bdc/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page introduces the SAP Business Data Cloud (BDC) Connector for Azure Databricks, which allows you to share data from [SAP BDC](https://help.sap.com/docs/business-data-cloud) to Azure Databricks and from Azure Databricks to SAP BDC using [OpenSharing](<opensharing/_index.md>).

Note

If you elect to use the SAP BDC Connector to share SAP BDC data to Azure Databricks, Databricks may disclose certain usage and operations information to SAP relating to your use of that data, including identifying your organization in connection with such information. See [Usage data shared with SAP](#shared-data) for more details.

## What is the SAP BDC Connector for Azure Databricks?

The SAP BDC Connector for Azure Databricks enables seamless and secure data sharing between SAP BDC and the Databricks Data + AI Platform. With this connector, organizations can access and analyze SAP BDC data directly from their Azure Databricks workspace that is enabled for Unity Catalog, eliminating data silos and reducing the complexity and cost of traditional data extraction.

The connector is integrated with Azure Databricks and utilizes OpenSharing for live, zero-copy access to SAP BDC data products. OpenSharing is a secure data sharing platform that allows you to share data and AI assets.

Using OpenSharing, data remains in place and is not moved or replicated. This allows users to combine multiple data sources while maintaining full governance and auditing through Unity Catalog. Security protocols such as mutual Transport Layer Security (mTLS) and OpenID Connect (OIDC) are implemented for safe data exchanges.

## How do you share data between Azure Databricks and SAP BDC?

To share data between Azure Databricks and SAP BDC, an Azure Databricks workspace admin with `CREATE PROVIDER` and `CREATE RECIPIENT` privileges and an SAP BDC admin must first establish a connection:

1. Ensure you have a workspace that is enabled for Unity Catalog. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).
2. Ensure you have OpenSharing set up in your workspace. See [Set up OpenSharing for your account (for providers)](<set_up.md>).
3. An Azure Databricks admin creates a connection by sending their connection identifier information to an SAP BDC admin. See [Step 1: Obtain a connection identifier for an SAP BDC admin](<create_connection.md#connection-identifier>).
4. The SAP BDC admin uses the connection identifier to set up a Third Party Connection and sends the invitation link back to the Azure Databricks admin. See [the SAP BDC documentation](https://help.sap.com/docs/business-data-cloud/administering-sap-business-data-cloud/provision-sap-business-data-cloud-connector-for-supported-external-systems).
5. The Azure Databricks admin finishes setting up the SAP BDC connection using the invitation link from the SAP BDC admin. See [Step 2: Create an SAP BDC connection](<create_connection.md#create-connection>).
6. Use OpenSharing to share and receive data between Azure Databricks and SAP BDC.
   - [Create a catalog from a share](<read_data_databricks/_index.md>)
   - [Grant SAP Business Data Cloud (BDC) recipients access to OpenSharing data shares](<share_to_sap.md>).

## SAP BDC semantic metadata

When you mount SAP BDC shares to Unity Catalog catalogs on Azure Databricks, semantic metadata such as table and column comments, primary keys, foreign keys, and governance tags syncs automatically into Unity Catalog, making SAP data more understandable and discoverable. You can use this metadata across Azure Databricks, including in Catalog Explorer, SQL queries, Genie Agents, and governance policies.

See [SAP BDC semantic metadata](<semantic_metadata.md>).

## Usage data shared with SAP

Azure Databricks may disclose to SAP certain usage and operations information relating to initial workloads on Azure Databricks that include SAP BDC data shared by customers through the SAP BDC Connector, on an unaggregated and unanonymized, per-workload basis, for billing and administrative purposes. This information may include the volume of SAP BDC data and its ratio to non-SAP BDC data in those workloads, the date and time of those workloads, and your organization’s effective price for Azure Databricks consumption represented by those workloads.
