---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure_c3570c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a connection to Databricks using the Databricks JDBC Driver (Simba)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/configure)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure a connection to the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/configure](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page applies to the Simba JDBC Driver (Legacy), versions below version 3. Databricks strongly recommends migrating to the [Databricks JDBC Driver](<jdbc_oss.md>) for JDBC connectivity. It includes improvements such as support for Unity Catalog metric views, transactions that span multiple SQL statements, stored procedures, faster large-result retrieval, and built-in client telemetry.

This page describes how to configure a connection to Azure Databricks using the [Databricks JDBC Driver](<jdbc.md>).

To configure a connection, combine the following settings into a JDBC connection URL or a programmatic collection of connection properties:

- [Compute resource settings](<compute_1b02e7.md>)
- [Authentication settings](<authentication_0641b1/_index.md>)
- [Driver capability settings](<capability_6cf116.md>) (optional)

## Connection URL format

JDBC connection URLs use the following format:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>[;<setting1>=<value1>;<setting2>=<value2>;<settingN>=<valueN>]
```

- For `<server-hostname>` and `<http-path>` values, see [Compute settings for the Databricks JDBC Driver (Simba)](<compute_1b02e7.md>).
- Replace `<setting>=<value>` with your connection properties.

## Java example

The following example shows how to configure connection properties in Java:

```java
package org.example;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.sql.Statement;
import java.util.Properties;

public class Main {
  public static void main(String[] args) throws Exception {
    Class.forName("com.databricks.client.jdbc.Driver");
    String url = "jdbc:databricks://" + System.getenv("DATABRICKS_SERVER_HOSTNAME") + ":443";
    Properties p = new java.util.Properties();
    p.put("httpPath", System.getenv("DATABRICKS_HTTP_PATH"));
    p.put("<setting1>", "<value1>");
    p.put("<setting2>", "<value2>");
    p.put("<settingN>", "<valueN>");
    try (Connection conn = DriverManager.getConnection(url, p)) {
      Statement stmt = conn.createStatement();
      try (ResultSet rs = stmt.executeQuery("<query>")) {
        ResultSetMetaData md = rs.getMetaData();
        String[] columns = new String[md.getColumnCount()];
        for (int i = 0; i < columns.length; i++) {
          columns[i] = md.getColumnName(i + 1);
        }
        while (rs.next()) {
          System.out.print("Row " + rs.getRow() + "=[");
          for (int i = 0; i < columns.length; i++) {
            if (i != 0) {
              System.out.print(", ");
            }
            System.out.print(columns[i] + "='" + rs.getObject(i + 1) + "'");
          }
          System.out.println(")]");
        }
      }
    }
    System.exit(0);
  }
}
```

- Set the `DATABRICKS_SERVER_HOSTNAME` and `DATABRICKS_HTTP_PATH` environment variables to your compute resource's **Server Hostname** and **HTTP Path** values. See [Compute settings for the Databricks JDBC Driver (Simba)](<compute_1b02e7.md>) and your operating system's documentation.
- Replace `<setting>` and `<value>` with your [authentication settings](<authentication_0641b1/_index.md>) and any [driver capability settings](<capability_6cf116.md>).
- Replace `<query>` with a SQL `SELECT` query string.

Choose a connection URL or connection properties based on the requirements of your application, tool, or SDK.
