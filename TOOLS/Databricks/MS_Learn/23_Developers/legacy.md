---
id: "TOOLS/Databricks/MS_Learn/23_Developers/legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy Databricks JDBC Driver

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/legacy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure settings for legacy Databricks JDBC Driver 2.6.22 and below.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/legacy](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes authentication settings for legacy Databricks JDBC Driver versions 2.6.22 and below. For version 3 and above, see [Databricks JDBC Driver](<jdbc_oss.md>).

Warning

Use the most secure authentication flow available. The authentication methods on this page carry risks not present in other flows. Only use these methods when more secure options, such as managed identities, aren't viable.

## Requirements

The legacy driver requires the `transportMode` and `SSL` properties. Set these to `http` and `1`, respectively.

For `<server-hostname>` and `<http-path>` values, see the procedures at the end of this page. For a complete Java example, see [Authentication settings for the Databricks JDBC Driver (Simba)](<authentication_0641b1/_index.md>).

## Personal access token authentication

### Connection URL

```
jdbc:spark://<server-hostname>:443;httpPath=<http-path>;transportMode=http;SSL=1;UID=token;PWD=<personal-access-token>
```

Replace `<personal-access-token>` with your Azure Databricks personal access token.

### Java

```java
// ...
String url = "jdbc:spark://<server-hostname>:443;httpPath=<http-path>;transportMode=http;SSL=1";
Properties p = new java.util.Properties();
p.put("UID", "token");
p.put("PWD", "<personal-access-token>");
// ...
DriverManager.getConnection(url, p);
// ...
```

## Microsoft Entra ID token authentication

Authenticate using a Microsoft Entra ID token.

### Connection URL

```
jdbc:spark://<server-hostname>:443;httpPath=<http-path>;transportMode=http;SSL=1;AuthMech=11;Auth_Flow=0;Auth_AccessToken=<microsoft-entra-id-token>
```

Replace `<microsoft-entra-id-token>` with your Microsoft Entra ID token.

### Java

```java
String url = "jdbc:spark://<server-hostname>:443;httpPath=<http-path>;transportMode=http;SSL=1";
Properties p = new java.util.Properties();
p.put("AuthMech", "11");
p.put("Auth_Flow", "0");
p.put("Auth_AccessToken", "<microsoft-entra-id-token>");
// ...
DriverManager.getConnection(url, p);
// ...
```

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
