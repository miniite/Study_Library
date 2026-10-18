---
id: "TOOLS/Databricks/MS_Learn/23_Developers/compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute settings for the Databricks ODBC Driver

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks compute resource settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/compute](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure Azure Databricks compute resource settings for the [Databricks ODBC Driver](<odbc.md>).

## Required settings

Configure the following settings to connect to a Azure Databricks compute resource:

| Setting | Description |
| --- | --- |
| `Driver` | The driver's full installation path. See [Download and install the Databricks ODBC Driver](<download.md>). |
| `Host` | The **Server Hostname** value from your Azure Databricks compute resource. |
| `Port` | `443` |
| `HTTPPath` | The **HTTP Path** value from your Azure Databricks compute resource. |
| `SSL` | `1` |
| `ThriftTransport` | `2` |
| `Schema` (optional) | The name of the default schema. |
| `Catalog` (optional) | The name of the default catalog. |

## DSN format

```ini
[Databricks]
Driver=<path-to-driver>
Host=<server-hostname>
Port=443
HTTPPath=<http-path>
SSL=1
ThriftTransport=2
<setting1>=<valueN>
<setting2>=<value2>
<settingN>=<valueN>
```

## DSN-less connection string

The following example includes line breaks for readability. Remove them in your actual connection string.

```
Driver=<path-to-driver>;
Host=<server-hostname>;
Port=443;
HTTPPath=<http-path>;
SSL=1;
ThriftTransport=2;
<setting1>=<valueN>;
<setting2>=<value2>;
<settingN>=<valueN>
```

Replace `<setting>` and `<value>` with your [authentication settings](<authentication_fdbf89/_index.md>) and any [driver capability settings](<capability.md>).

To get the values for `<server-hostname>` and `<http-path>`, see the following sections.

To get the connection details for an Azure Databricks [cluster](<../18_Compute/configure/_index.md>):

1. Log in to your Azure Databricks workspace.
2. In the sidebar, click **Compute**.
3. In the list of available clusters, click the target cluster's name.
4. On the **Configuration** tab, expand **Advanced options**.
5. Click the **JDBC/ODBC** tab.
6. Copy the connection details that you need, such as **Server Hostname**, **Port**, and **HTTP Path**.

To get the connection details for a Databricks SQL [warehouse](<../18_Compute/sql_warehouse.md>), do the following:

1. Log in to your Azure Databricks workspace.
2. In the sidebar, under **SQL**, click **SQL Warehouses**.
3. In the list of available warehouses, click the target warehouse's name.
4. On the **Connection Details** tab, copy the connection details that you need, such as **Server hostname**, **Port**, and **HTTP path**.

To use the driver with an Azure Databricks [cluster](<../18_Compute/configure/_index.md>), there are two [permissions](<../18_Compute/clusters_manage/_index.md>) that the calling user or service principal needs when connecting to or restarting the cluster:

- CAN ATTACH TO permission to connect to the running cluster.
- CAN RESTART permission to automatically trigger the cluster to start if its state is terminated when connecting.

To use the driver with a Databricks SQL [warehouse](<../18_Compute/sql_warehouse.md>), the calling user or service principal needs CAN USE [permission](<../26_Security_compliance/access_control/_index.md>). The Databricks SQL warehouse automatically starts if it was stopped.

Note

Databricks SQL warehouses are recommended when using Microsoft Power BI in **DirectQuery** mode.
