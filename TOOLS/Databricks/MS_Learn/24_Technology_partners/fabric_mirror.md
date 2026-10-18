---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/fabric_mirror"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric-mirror"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Microsoft Fabric to read data that is registered in Unity Catalog

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric-mirror)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Microsoft Fabric to read data that is registered in Unity Catalog using OneLake shortcuts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric-mirror](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric-mirror); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to use Microsoft Fabric to read data that is registered in Unity Catalog using OneLake shortcuts. Microsoft Fabric initiates the connection and creates shortcuts to the data in Azure Data Lake Storage.

Note

To publish a Unity Catalog catalog from Azure Databricks to Fabric instead, see [Publish a Unity Catalog catalog to Microsoft Fabric](<fabric_publish.md>).

## Overview of the Fabric integration with Unity Catalog

Azure Databricks uses Azure Data Lake Storage for open, accessible, and low-cost storage. Unity Catalog manages and governs that data based on user-defined policies. Microsoft Fabric lets users read some of these tables registered in Unity Catalog using a file shortcut.

To enable users to read data registered in Unity Catalog from Fabric, a Fabric catalog administrator creates OneLake shortcuts that point to the data registered in Unity Catalog. In the Fabric sharing feature, an initial handshake is made with Unity Catalog's open APIs to vend credentials that give access to the underlying storage paths for supported tables. When the handshake is confirmed, Fabric creates OneLake shortcuts to data stored in Azure Data Lake Storage. The credentials that are provided by Unity Catalog are short-lived, refreshed every hour, and can be revoked using Unity Catalog to deny Fabric user access.

Note

When you use Fabric to read data that is registered in Unity Catalog, it is important to understand the following:

- "Mirrored Azure Databricks Catalog" items in Fabric do not replicate data. Credentials to access data are fetched on-demand from Fabric engines using Unity Catalog APIs. Azure Databricks has an open platform based on the lakehouse architecture: data copies are not required or advised.
- Fabric engines perform authorization with Unity Catalog using short-lived credentials tied to the identity of the user who configured the connection, not the user who is querying the actual data. Fabric engines do not apply Unity Catalog governance and security policies to Fabric users. In other words, when a table is exposed in Fabric, no Unity Catalog-governed access controls on that table apply to Fabric users. This can lead to potential violations of corporate information security policies.

## Requirements

To access Unity Catalog data using Fabric, the user who configures the connection to Azure Databricks from Fabric must have permission to get temporary credentials using Unity Catalog open API credential vending.

The configuring user requires the `EXTERNAL USE SCHEMA` privilege on the Unity Catalog schema containing the tables accessed by Fabric. See [Enable external data access to Unity Catalog](<../06_Data_guides/admin.md>). After the connection is made, no downstream Fabric users who have access to the connection are required to have this privilege, effectively bypassing Unity Catalog governance.

## Limitations

Using Fabric to read data that is registered in Unity Catalog does not support the following:

- Existing Unity Catalog security policies on downstream users in Fabric.
- Views, materialized views, and streaming tables.
- OpenSharing catalogs.
- Lakehouse Federation catalogs.
- Tables that use row-level filters or column masks.
- Tables that do not use Delta Lake as the format.
- Unity Catalog lineage for operations performed in Fabric.

Using Fabric also requires a running Fabric capacity to perform metadata scans and refreshes, which adds cost.

Note

These limitations do not apply when you use Power BI Direct Query with Unity Catalog registered data. See [Alternatives for accessing data registered in Unity Catalog](#alternatives).

## How to read Unity Catalog data using Fabric

For complete instructions, see the [Microsoft documentation on configuring Fabric shortcuts](https://learn.microsoft.com/en-us/fabric/database/mirrored-database/azure-databricks).

## Alternatives for accessing data registered in Unity Catalog

Azure Databricks uses Azure Data Lake Storage for open, accessible, and low-cost storage. Learn more in [Best practices for Azure cloud storage with Unity Catalog](<../06_Data_guides/cloud_storage/_index.md>). If you are uncomfortable with the risk exposure and limitations associated with the Fabric sharing feature, Databricks recommends the following paths for accessing data registered in Unity Catalog:

- [Publish a Unity Catalog catalog to Microsoft Fabric](<fabric_publish.md>)
- [Power BI with Azure Databricks](<power_bi.md>)
- [Run Databricks notebooks using Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook)
