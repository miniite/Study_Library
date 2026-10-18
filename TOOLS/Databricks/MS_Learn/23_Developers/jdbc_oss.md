---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jdbc_oss"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks JDBC Driver

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to get started with the open source Databricks JDBC Driver, which enables you to connect participating apps, tools, and SDKs to Azure Databricks through JDBC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The Databricks JDBC Driver [source code](https://github.com/databricks/databricks-jdbc) is publicly available under the [Apache 2.0 license](https://github.com/databricks/databricks-jdbc/blob/main/LICENSE).

This reflects Databricks' commitment to transparency, collaboration, and the power of community-driven development. Contributions from developers, users, and the community are welcome. To get started, see the [Contribution Guidelines](https://github.com/databricks/databricks-jdbc/blob/main/CONTRIBUTING.md).

The Databricks JDBC Driver enables you to connect tools such as [DataGrip](<datagrip.md>), [DBeaver](<dbeaver.md>), and [SQL Workbench/J](https://learn.microsoft.com/en-us/azure/databricks/archive/partners/workbenchj) to Azure Databricks through Java Database Connectivity (JDBC), an industry-standard specification for accessing database management systems.

This driver has implemented the JDBC APIs and provides core functionality including OAuth, Cloud Fetch, and features such as Unity Catalog volume ingestion. It runs native query mode and supports native parameterized query, and can run using [Statement Execution APIs](https://docs.databricks.com/api/statement-execution/v1/statement-execution), which provides the beneficial query result retention feature, or Thrift.

This page provides information on installing and using the Databricks JDBC Driver, version 3 and above. For information about the Simba JDBC Driver (Legacy), below version 3, see [Simba JDBC Driver (Legacy)](<jdbc.md>).

## Requirements

To use the Databricks JDBC Driver, the following requirements must be met:

- Java Runtime Environment (JRE) 11.0 or above. CI testing is supported on JRE 11, 17, and 21.

A dedicated JDK 8 branch is available for users that require compatibility with Java 8. Users can build a JAR from this branch as needed. This branch is synced with the main branch periodically, but community contributions are welcome to keep it updated. See [Databricks JDBC driver JDK 8 branch](https://github.com/databricks/databricks-jdbc/tree/jdk-8).

## Install the driver

The Databricks JDBC Driver is published in the [Maven Repository](https://mvnrepository.com/artifact/com.databricks/databricks-jdbc). You can also download the driver manually from the [Databricks JDBC Driver download page](https://www.databricks.com/spark/jdbc-drivers-download).

To install the driver, you can do any of the following:

- For Maven projects, add the following dependency to the project's `pom.xml` file to instruct Maven to automatically download the JDBC driver with the specified version:

  ```xml
  <dependency>
    <groupId>com.databricks</groupId>
    <artifactId>databricks-jdbc</artifactId>
    <version>3.3.3</version>
    <scope>runtime</scope>
  </dependency>
  ```
- For Gradle projects, add the following dependency to the project's build file to instruct Gradle to automatically download the JDBC driver with the specified version:

  ```groovy
  implementation 'com.databricks:databricks-jdbc:3.3.3'
  ```

To view the dependency syntax for other project types, and to get the latest version number of the Databricks JDBC Driver, see the [Maven Repository](https://mvnrepository.com/artifact/com.databricks/databricks-jdbc).

## Additional resources

- [Configure a connection URL](<configure_35cde8.md>)
- [Authentication properties](<properties/_index.md>)
- [SQL configuration properties](<properties/_index.md>)
- [SSL trust store configuration](<properties/_index.md>)
- [Enable logging](<properties/_index.md>)
- [Manage files in volumes](<volumes_0a4098.md>)
- [Example: Run a query using the JDBC Driver](<example/_index.md>)
- [Example: Use transactions](<example/_index.md>)
- [Work with metric view metadata using the Databricks JDBC Driver](<metadata.md>)
- [DataGrip integration with Azure Databricks](<datagrip.md>)
- [DBeaver integration with Azure Databricks](<dbeaver.md>)
- [Connect to SQL Workbench/J](https://learn.microsoft.com/en-us/azure/databricks/archive/partners/workbenchj)

- [Connect to Qlik Replicate](<../24_Technology_partners/qlik.md>)

- [Connect to StreamSets](<../24_Technology_partners/streamsets.md>)
- [Connect to MicroStrategy](<../24_Technology_partners/microstrategy.md>)
