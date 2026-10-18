---
id: "TOOLS/Databricks/MS_Learn/23_Developers/download_7240b6"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/download"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Download and reference the Databricks JDBC Driver (Simba)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/download)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to download and reference the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/download](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/download); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page applies to the Simba JDBC Driver (Legacy), versions below version 3. Databricks strongly recommends migrating to the [Databricks JDBC Driver](<jdbc_oss.md>) for JDBC connectivity. It includes improvements such as support for Unity Catalog metric views, transactions that span multiple SQL statements, stored procedures, faster large-result retrieval, and built-in client telemetry.

This page describes how to download and reference the [Databricks JDBC Driver](<jdbc.md>).

Before downloading the driver, review the [JDBC ODBC driver license](https://databricks.com/jdbc-odbc-driver-license).

## Manually download the driver

Some tools, such as [DataGrip](<datagrip.md>), [DBeaver](<dbeaver.md>), and [SQL Workbench/J](https://learn.microsoft.com/en-us/azure/databricks/archive/partners/workbenchj), require you to manually download the JDBC driver before connecting to Azure Databricks.

If you use Maven or Gradle, these tools download the driver automatically. Skip to [Reference the driver in Java](#reference-the-driver-in-java).

To manually download the driver:

1. Go to the [All JDBC Driver Versions (Open Source)](https://www.databricks.com/spark/jdbc-drivers-archive) download page.
2. Click **Download** for the latest version. The driver is a `.jar` file that doesn't require installation.

## Reference the driver in Java

Choose one of the following methods to reference the JDBC driver in your Java code:

- **Manual download**: Add the downloaded `.jar` file to your Java classpath.
- **Maven**: Add this dependency to your `pom.xml` file:

  ```xml
  <dependency>
    <groupId>com.databricks</groupId>
    <artifactId>databricks-jdbc</artifactId>
    <version>2.7.5</version>
  </dependency>
  ```
- For Gradle projects, add this dependency to your build file:

  ```groovy
  implementation 'com.databricks:databricks-jdbc:2.7.5'
  ```

For other build tools and the latest version number, see the [Maven Central Repository](https://central.sonatype.com/artifact/com.databricks/databricks-jdbc).

## Additional resources

Configure your Azure Databricks connection:

- [Compute settings for the Databricks JDBC Driver (Simba)](<compute_1b02e7.md>)
- [Authentication settings for the Databricks JDBC Driver (Simba)](<authentication_0641b1/_index.md>)
- [Driver capability settings for the Databricks JDBC Driver (Simba)](<capability_6cf116.md>)
