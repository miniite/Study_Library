---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/09_Databricks_Utilities_API_library"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Databricks Utilities API library

[← Widgets utility (dbutils.widgets)](<08_Widgets_utility_dbutils_widgets.md>) · [overview ↑](<_index.md>) · section 9/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Databricks Utilities API (`dbutils-api`) library is [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver#platform-feature-lifecycle). Databricks recommends that you use one of the following instead:

- [Databricks Utilities for Python](<../sdk_python/_index.md>)
- [Databricks Utilities for Scala, with Java](<../sdk_java/_index.md>)
- [Databricks Utilities for Scala, with Scala](<../sdk_java/_index.md>)

To accelerate application development, it can be helpful to compile, build, and test applications before you deploy them as production jobs. To enable you to compile against Databricks Utilities, Databricks provides the `dbutils-api` library. You can download the `dbutils-api` library from the [DBUtils API](https://mvnrepository.com/artifact/com.databricks/dbutils-api) webpage on the Maven Repository website or include the library by adding a dependency to your build file:

- SBT

  ```scala
  libraryDependencies += "com.databricks" % "dbutils-api_TARGET" % "VERSION"
  ```
- Maven

  ```xml
  <dependency>
      <groupId>com.databricks</groupId>
      <artifactId>dbutils-api_TARGET</artifactId>
      <version>VERSION</version>
  </dependency>
  ```
- Gradle

  ```bash
  compile 'com.databricks:dbutils-api_TARGET:VERSION'
  ```

Replace `TARGET` with the desired target (for example, `2.12`) and `VERSION` with the desired version (for example, `0.0.5`). For a list of available targets and versions, see the [DBUtils API](https://mvnrepository.com/artifact/com.databricks/dbutils-api) webpage on the Maven Repository website.

Once you build your application against this library, you can deploy the application.

Important

The `dbutils-api` library only allows you to locally compile an application that uses `dbutils`, not to run it. To run the application, you must deploy it in Azure Databricks.

## Limitations

Calling `dbutils` inside of executors can produce unexpected results or errors.

If you need to run file system operations on executors using `dbutils`, refer to [Parallelize filesystem operations](https://kb.databricks.com/dbfs/parallelize-fs-operations.html).

For information about executors, see [Cluster Mode Overview](https://spark.apache.org/docs/latest/cluster-overview.html) on the Apache Spark website.
