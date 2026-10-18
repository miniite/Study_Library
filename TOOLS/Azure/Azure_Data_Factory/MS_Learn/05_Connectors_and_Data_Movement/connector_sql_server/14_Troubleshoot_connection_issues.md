---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sql_server/14_Troubleshoot_connection_issues"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data to and from SQL Server by using Azure Data Factory or Azure Synapse Analytics - Troubleshoot connection issues

[← Native change data capture](<13_Native_change_data_capture.md>) · [overview ↑](<_index.md>) · section 14/14 of [Copy and transform data to and from SQL Server by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/14)** - Learn about how to copy and transform data to and from SQL Server database that is on-premises or in an Azure VM by using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/connector-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Configure your SQL Server instance to accept remote connections. Start **SQL Server Management Studio**, right-click **server**, and select **Properties**. Select **Connections** from the list, and select the **Allow remote connections to this server** check box.

    ![Enable remote connections](<../../_media/AllowRemoteConnections_269c41.png>)

    For detailed steps, see [Configure the remote access server configuration option](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-remote-access-server-configuration-option).

2. Start **SQL Server Configuration Manager**. Expand **SQL Server Network Configuration** for the instance you want, and select **Protocols for MSSQLSERVER**. Protocols appear in the right pane. Enable TCP/IP by right-clicking **TCP/IP** and selecting **Enable**.

    ![Enable TCP/IP](<../../_media/EnableTCPProptocol_e3b2fe.png>)

    For more information and alternate ways of enabling TCP/IP protocol, see [Enable or disable a server network protocol](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/enable-or-disable-a-server-network-protocol).

3. In the same window, double-click **TCP/IP** to launch the **TCP/IP Properties** window.
4. Switch to the **IP Addresses** tab. Scroll down to see the **IPAll** section. Write down the **TCP Port**. The default is **1433**.
5. Create a **rule for the Windows Firewall** on the machine to allow incoming traffic through this port. 
6. **Verify connection**: To connect to SQL Server by using a fully qualified name, use SQL Server Management Studio from a different machine. An example is `"<machine>.<domain>.corp.<company>.com,1433"`.

## Upgrade the SQL Server version

To upgrade the SQL Server version, in **Edit linked service** page, select **Recommended** under **Version** and configure the linked service by referring to [Linked service properties for the recommended version](#recommended-version).

## Differences between the recommended and the legacy version

The table below shows the differences between SQL Server using the recommended and the legacy version.

| Recommended version | Legacy version | 
|:--- |:--- |
| Support TLS 1.3 via `encrypt` as `strict`. | TLS 1.3 is not supported.|

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
