---
id: "TOOLS/Databricks/MS_Learn/23_Developers/compute_1b02e7"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute settings for the Databricks JDBC Driver (Simba)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks compute resource settings for the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/compute](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page applies to the Simba JDBC Driver (Legacy), versions below version 3. Databricks strongly recommends migrating to the [Databricks JDBC Driver](<jdbc_oss.md>) for JDBC connectivity. It includes improvements such as support for Unity Catalog metric views, transactions that span multiple SQL statements, stored procedures, faster large-result retrieval, and built-in client telemetry.

This page describes how to configure Azure Databricks compute resource settings for the [Databricks JDBC Driver](<jdbc.md>).

Note

The JDBC driver doesn't support connecting to job clusters.

## Required settings

Configure the following settings to connect to a Azure Databricks compute resource:

| Setting | Description |
| --- | --- |
| `Host` | The **Server Hostname** value from your Azure Databricks compute resource. |
| `Port` | `443` |
| `HTTPPath` | The **HTTP Path** value from your Azure Databricks compute resource. |
| `SSL` | `1` |
| `Schema` (optional) | The name of the default schema. |
| `Catalog` (optional) | The name of the default catalog. |

## Connection URL format

Use the following format for the JDBC connection URL:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>[;<setting1>=<value1>;<setting2>=<value2>;<settingN>=<valueN>]
```

## Java example

The following example shows how to establish a connection using Java:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("<setting1>", "<value1>");
p.put("<setting2>", "<value2>");
p.put("<settingN>", "<valueN>");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```

For a complete example, see [Authentication settings for the Databricks JDBC Driver (Simba)](<authentication_0641b1/_index.md>).

Replace the `<setting>` and `<value>` placeholders with your [authentication settings](<authentication_0641b1/_index.md>) and any [driver capability settings](<capability_6cf116.md>).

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
