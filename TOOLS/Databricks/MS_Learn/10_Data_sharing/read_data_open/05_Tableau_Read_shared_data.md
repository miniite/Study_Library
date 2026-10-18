---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open/05_Tableau_Read_shared_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared with bearer tokens - Tableau: Read shared data

[← Power BI: Read shared data](<04_Power_BI_Read_shared_data.md>) · [overview ↑](<_index.md>) · section 5/5 of [Read data shared with bearer tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to read data that has been shared with you using the OpenSharing open sharing protocol, which uses a credential file (token-based security) for access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Tableau OpenSharing connector allows you to discover, analyze, and visualize datasets that are shared with you through the OpenSharing open protocol.

Warning

Tableau is deprecating the OpenSharing connector on [Tableau Exchange](https://exchange.tableau.com/products/1019). If the connector fails to load, Tableau shows a generic username and password prompt instead of the **Upload Share file** option. To read shared data, use a supported client instead, such as [Power BI](#power-bi), [Pandas](#pandas), or [Apache Spark](#apache-spark). If you have a Unity Catalog-enabled Azure Databricks workspace, ask the provider to share the data with you using [Databricks-to-Databricks sharing](<../read_data_databricks/_index.md>).

### Requirements

- Tableau Desktop and Tableau Server 2024.1 or above
- Access to the credential file that was shared by the data provider. See [Get access in the Databricks-to-Open sharing model](<../recipient/_index.md>).

### Connect to Azure Databricks

To connect to Azure Databricks using the OpenSharing connector, do the following:

1. Go to [Tableau Exchange](https://exchange.tableau.com/products/1019), follow the instructions to download the OpenSharing Connector, and put it in an appropriate desktop folder.
2. Open Tableau Desktop.
3. On the **Connectors** page, search for “OpenSharing by Databricks”.
4. Select **Upload Share file**, and choose the credential file that was shared by the provider.
5. Click **Get Data**.
6. In the Data Explorer, select the table.
7. Optionally add SQL filters or row limits.
8. Click **Get Table Data**.

### Limitations

The Tableau OpenSharing Connector has the following limitations:

- The data that the connector loads must fit into the memory of your machine. To manage this requirement, the connector limits the number of imported rows to the row limit that you set in Tableau.
- All columns are returned as type `String`.
- SQL Filter only works if your OpenSharing server supports [predicateHint](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#request-body).
- Deletion vectors are not supported.
- Column mapping is not supported.

## OpenSharing Python connector limitations

These limitations are specific to the OpenSharing Python connector:

- The OpenSharing Python connector 1.1.0+ supports snapshot queries on tables with column mapping but CDF queries on tables with column mapping are not supported.
- The OpenSharing Python connector fails CDF queries with `use_delta_format=True` if the schema changed during the queried version range.

## Streaming table limitations

You can only read the current snapshot of a shared streaming table. The following features are not supported for streaming tables in Databricks-to-Open sharing:

- Querying the table's history data
- Querying the table's change data feed (CDF)
- Using the table as a source for Spark Structured Streaming

## Materialized view limitations

You can only read the current snapshot of a shared materialized view. Using a materialized view as a source for Spark Structured Streaming is not supported in Databricks-to-Open sharing.

## Request a new credential

If your credential activation URL or downloaded credential is lost, corrupted, or compromised, or your credential expires without your provider sending you a new one, contact your provider to request a new credential.

If you're a Azure Databricks recipient who imported the credential as a provider object in Unity Catalog, apply the new credential using the Databricks REST API. See [Rotate credentials for open recipients](<../manage_provider/_index.md>).
