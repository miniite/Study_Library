---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open/04_Power_BI_Read_shared_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared with bearer tokens - Power BI: Read shared data

[← Pandas: Read shared data](<03_Pandas_Read_shared_data.md>) · [Tableau: Read shared data →](<05_Tableau_Read_shared_data.md>) · section 4/5 of [Read data shared with bearer tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to read data that has been shared with you using the OpenSharing open sharing protocol, which uses a credential file (token-based security) for access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Power BI OpenSharing connector allows you to discover, analyze, and visualize datasets shared with you through the OpenSharing open protocol.

### Requirements

- Power BI Desktop 2.99.621.0 or above.
- Access to the credential file that was shared by the data provider. See [Get access in the Databricks-to-Open sharing model](<../recipient/_index.md>).

### Connect to Databricks

To connect to Azure Databricks using the OpenSharing connector, do the following:

1. Open the shared credential file with a text editor to retrieve the endpoint URL and the token.
2. Open Power BI Desktop.
3. On the **Get Data** menu, search for **OpenSharing**.
4. Select the connector and click **Connect**.
5. Enter the endpoint URL that you copied from the credentials file into the **OpenSharing Server URL** field.
6. Optionally, in the **Advanced Options** tab, set a **Row Limit** for the maximum number of rows that you can download. This is set to 1 million rows by default.
7. Click **OK**.
8. For **Authentication**, copy the token that you retrieved from the credentials file into **Bearer Token**.
9. Click **Connect**.

### Limitations of the Power BI OpenSharing connector

The Power BI OpenSharing Connector has the following limitations:

- The data that the connector loads must fit into the memory of your machine. To manage this requirement, the connector limits the number of imported rows to the **Row Limit** that you set under the Advanced Options tab in Power BI Desktop.
