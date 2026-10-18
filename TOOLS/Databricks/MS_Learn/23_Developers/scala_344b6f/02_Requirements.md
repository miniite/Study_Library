---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_344b6f/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session-scoped Scala and Java UDFs - Requirements

[← Choose your approach](<01_Choose_your_approach.md>) · [Access a Unity Catalog secret from a session-scoped Scala UDF →](<03_Access_a_Unity_Catalog_secret_from.md>) · section 2/6 of [Session-scoped Scala and Java UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Create session-scoped Scala and Java UDFs in Azure Databricks, including inline Scala UDFs, Java UDFs from JARs, and null-handling best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala](https://learn.microsoft.com/en-us/azure/databricks/udf/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Scala UDFs on Unity Catalog-enabled compute with standard access mode require Databricks Runtime 14.2 or above.
- ARM instance support for Scala UDFs on Unity Catalog-enabled clusters requires Databricks Runtime 15.2 or above.
- Registering a Java UDF from a JAR with `spark.udf.registerJavaFunction` requires Databricks Runtime 18 LTS or above. See [Register a Java UDF from a JAR](#register-a-java-udf-from-a-jar).
- Accessing a Unity Catalog secret from a session-scoped Scala UDF requires Databricks Runtime 19 or above on classic compute with standard access mode. In a serverless JAR job, secret access requires [environment version 6 or above](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/). See [UDF requirements and permissions](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).

Important

Build your JAR against the same Scala and Apache Spark versions as the compute that runs it. A mismatch can cause the UDF to fail at registration or call time.

- **Classic compute**: Match the Scala and Spark versions of your Databricks Runtime version. See the **System environment** section of the [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for your version. For example, Databricks Runtime 18 LTS uses Scala 2.13.16 and Apache Spark 4.0.
- **Serverless compute**: Match the Scala version of your Environment Version. See [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/).

Mark the Apache Spark dependency as `provided` so it isn't bundled into your JAR. Only include third-party dependencies your UDF uses.

## Register a function as a UDF

Register a Scala function as a UDF using `spark.udf.register`:

```scala
val squared = (s: Long) => {
  s * s
}
spark.udf.register("square", squared)
```

## Call the UDF in Spark SQL

Create a temp view, then call the UDF in a SQL query:

```scala
spark.range(1, 20).createOrReplaceTempView("test")
```

```sql
%sql select id, square(id) as id_squared from test
```

## Use UDF with DataFrames

You can also call a UDF using the DataFrame API:

```scala
import org.apache.spark.sql.functions.{col, udf}
val squared = udf((s: Long) => s * s)
display(spark.range(1, 20).select(squared(col("id")) as "id_squared"))
```
