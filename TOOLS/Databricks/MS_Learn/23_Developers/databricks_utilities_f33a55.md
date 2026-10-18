---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utilities_f33a55"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/databricks-utilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities with Databricks Connect for Scala

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/databricks-utilities)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Utilities with Databricks Connect for Scala. Databricks Connect allows you to connect popular applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/databricks-utilities](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/databricks-utilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article describes how to use [Databricks Utilities](<databricks_utils/_index.md>) with Databricks Connect for Scala. Databricks Connect enables you to connect popular IDEs, notebook servers, and custom applications to Azure Databricks clusters. See [Databricks Connect](<databricks_connect_fba110.md>).

Before you begin to use Databricks Connect, you must [set up the Databricks Connect client](<install_be563c.md>).

For the Python version of this article, see [Databricks Utilities with Databricks Connect for Python](<databricks_utilities.md>).

## Available Databricks Utilities

You use Databricks Connect to access Databricks Utilities as follows:

- Use `DBUtils.getDBUtils` to access the [Databricks File System (DBFS)](<../06_Data_guides/dbfs.md>) and [secrets](<databricks_utils/07_Secrets_utility_dbutils_secrets.md#secrets-utility-dbutilssecrets>) through Databricks Utilities. `DBUtils.getDBUtils` belongs to the [Databricks Utilities for Scala](https://central.sonatype.com/artifact/com.databricks/databricks-dbutils-scala_2.12/versions) library.
- No Databricks Utilities functionality other than the preceding utilities are available for Scala projects.
- Databricks Connect for Scala already declares a dependency on the Databricks Utilities for Scala library, so you do not need to explicitly declare this dependency in your Scala project's build file such as `build.sbt` for `sbt`, `pom.xml` for Maven, or `build.gradle` for Gradle.
- Authentication for the Databricks Utilities for Scala library is determined through initializing the `DatabricksSession` class in your Databricks Connect project for Scala.

Tip

You can also use the Databricks SDK for Java from Scala to access any available Databricks REST API, not just the preceding Databricks Utilities APIs. See the [databricks/databricks-sdk-java](https://github.com/databricks/databricks-sdk-java) repository in GitHub and also [Use Scala with the Databricks SDK for Java](<sdk_java/_index.md>).

## Example: Create a file in a volume

The following example shows how to use the Databricks Utilities for Scala library to automate a Unity Catalog volume. This example creates a file named `zzz_hello.txt` in the volume's path within the workspace, reads the data from the file, and then deletes the file.

```scala
import com.databricks.sdk.scala.dbutils.DBUtils

object Main {
  def main(args: Array[String]): Unit = {

    val filePath = "/Volumes/main/default/my-volume/zzz_hello.txt"
    val fileData = "Hello, Databricks!"
    val dbutils = DBUtils.getDBUtils()

    dbutils.fs.put(
      file = filePath,
      contents = fileData,
      overwrite = true
    )

    println(dbutils.fs.head(filePath))

    dbutils.fs.rm(filePath)
  }
}
```
