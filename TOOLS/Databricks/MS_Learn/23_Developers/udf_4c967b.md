---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf_4c967b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined functions in Databricks Connect for Scala

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/udf)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to use user-defined functions (UDFs) with Databricks Connect for Scala. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/udf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 14.1 and above.

[Databricks Connect for Scala](<scala_be49f3.md>) supports running user-defined functions (UDFs) on Databricks clusters from your local development environment.

This page describes how to execute user-defined functions with Databricks Connect for Scala.

For the Python version of this article, see [User-defined functions in Databricks Connect for Python](<udf_0f2953/_index.md>).

## Upload compiled class and JARs

For UDFs to work, the compiled classes and JARs must be uploaded to the cluster using the `addCompiledArtifacts()` API.

Note

The Scala used by the client must match the Scala version on the Azure Databricks cluster. To check the cluster's Scala version, see the “System Environment” section for the cluster's Databricks Runtime version in [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

The following Scala program sets up a simple UDF that squares values in a column.

```scala
import com.databricks.connect.DatabricksSession
import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.functions.{col, udf}

object Main {
  def main(args: Array[String]): Unit = {
    val spark = getSession()

    val squared = udf((x: Long) => x * x)

    spark.range(3)
      .withColumn("squared", squared(col("id")))
      .select("squared")
      .show()
  }

  def getSession(): SparkSession = {
    if (sys.env.contains("DATABRICKS_RUNTIME_VERSION")) {
      // On a Databricks cluster — reuse the active session
      SparkSession.active
    } else {
      // Locally with Databricks Connect — upload local JARs and classes
      DatabricksSession
        .builder()
        .addCompiledArtifacts(
          Main.getClass.getProtectionDomain.getCodeSource.getLocation.toURI
        )
        .getOrCreate()
    }
  }
}
```

`Main.getClass.getProtectionDomain.getCodeSource.getLocation.toURI` points to the same location as the project's compiled output (for example, target/classes or the built JAR). All compiled classes are uploaded to Databricks, not just `Main`.

```
target/scala-2.13/classes/
├── com/
│   ├── examples/
│   │   ├── Main.class
│   │   └── MyUdfs.class
│   └── utils/
│       └── Helper.class
```

When the Spark session is already initialized, further compiled classes and JARs can be uploaded using the
`spark.addArtifact()` API.

Note

When uploading JARs, all transitive dependency JARs must be included for upload. The APIs do not perform any automatic detection of transitive dependencies.

### UDFs with third-party dependencies

If you've added a Maven dependency in `build.sbt` that is used in a UDF but isn't available on the Databricks cluster, for example:

```
// In build.sbt
libraryDependencies += "org.apache.commons" % "commons-text" % "1.10.0"
```

```scala
// In your code
import org.apache.commons.text.StringEscapeUtils

// ClassNotFoundException thrown during UDF execution of this function on the server side
val escapeUdf = udf((text: String) => {
  StringEscapeUtils.escapeHtml4(text)
})
```

Use `spark.addArtifact()` with `ivy://` to download dependencies from Maven:

1. Add the `oro` library to your `build.sbt` file

   ```
   libraryDependencies ++= Seq(
     "org.apache.commons" % "commons-text" % "1.10.0" % Provided,
     "oro" % "oro" % "2.0.8"  // Required for ivy:// to work
   )
   ```
2. Add the artifact after creating the session with the `addArtifact()` API:

   ```scala
   def getSession(): SparkSession = {
     if (sys.env.contains("DATABRICKS_RUNTIME_VERSION")) {
       SparkSession.active
     } else {
       val spark = DatabricksSession.builder()
         .addCompiledArtifacts(Main.getClass.getProtectionDomain.getCodeSource.getLocation.toURI)
         .getOrCreate()

       // Convert Maven coordinates to ivy:// format
       // From: "org.apache.commons" % "commons-text" % "1.10.0"
       // To:   ivy://org.apache.commons:commons-text:1.10.0
       spark.addArtifact("ivy://org.apache.commons:commons-text:1.10.0")

       spark
     }
   }
   ```

## Typed Dataset APIs

Typed Dataset APIs allow one to run transformations such as `map()`, `filter()`, `mapPartitions()`, and aggregations on resulting datasets. Uploading the compiled class and JARs to the cluster using the `addCompiledArtifacts()` API also applies to these, so your code must behave differently depending on where it runs:

- **Local development** with Databricks Connect: Upload artifacts to the remote cluster.
- **Deployed on Databricks** running on the cluster: No need to upload anything because classes are already there.

The following Scala application uses the `map()` API to modify a number in a result column to a prefixed string.

```scala
import com.databricks.connect.DatabricksSession
import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.functions.{col, udf}

object Main {
  def main(args: Array[String]): Unit = {
    val sourceLocation = getClass.getProtectionDomain.getCodeSource.getLocation.toURI

    val spark = DatabricksSession.builder()
      .addCompiledArtifacts(sourceLocation)
      .getOrCreate()

    spark.range(3).map(f => s"row-$f").show()
  }
}
```

## External JAR dependencies

If you’re using a private or third-party library that isn't on the cluster:

```scala
import com.mycompany.privatelib.DataProcessor

// ClassNotFoundException thrown during UDF execution of this function on the server side
val myUdf = udf((data: String) => {
  DataProcessor.process(data)
})
```

Upload external JARs from your `lib/` folder when creating the session:

```scala
def getSession(): SparkSession = {
  if (sys.env.contains("DATABRICKS_RUNTIME_VERSION")) {
    SparkSession.active
  } else {
    val builder = DatabricksSession.builder()
      .addCompiledArtifacts(Main.getClass.getProtectionDomain.getCodeSource.getLocation.toURI)

     // Add all JARs from lib/ folder
     val libFolder = new java.io.File("lib")
     builder.addCompiledArtifacts(libFolder.toURI)

   builder.getOrCreate()
  }
}
```

This automatically uploads all JARs in your lib/ directory to Databricks when running locally.

## Projects with multiple modules

In a multi-module SBT project, `getClass.getProtectionDomain.getCodeSource.getLocation.toURI` only returns the current module's location. If your UDF uses classes from other modules, you'll get `ClassNotFoundException`.

```
my-project/
├── module-a/  (main application)
├── module-b/  (utilities - module-a depends on this)
```

Use `getClass` from a class in each module to get all their location and upload them separately:

```scala
// In module-a/src/main/scala/Main.scala
import com.company.moduleb.DataProcessor  // From module-b

def getSession(): SparkSession = {
  if (sys.env.contains("DATABRICKS_RUNTIME_VERSION")) {
    SparkSession.active
  } else {
    // Get location using a class FROM module-a
    val moduleALocation = Main.getClass
      .getProtectionDomain.getCodeSource.getLocation.toURI

    // Get location using a class FROM module-b
    val moduleBLocation = DataProcessor.getClass
      .getProtectionDomain.getCodeSource.getLocation.toURI

    DatabricksSession.builder()
      .addCompiledArtifacts(moduleALocation)  // Upload module-a
      .addCompiledArtifacts(moduleBLocation)  // Upload module-b
      .getOrCreate()
  }
}
```

## Limitations

- Support for UDFs on serverless compute always follows the initial corresponding minor release of Databricks Connect. For supported versions, see the [version compatibility table](<requirements.md#versions>).
