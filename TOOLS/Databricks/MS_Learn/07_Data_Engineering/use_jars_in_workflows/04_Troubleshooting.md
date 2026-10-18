---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_jars_in_workflows/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run JARs on serverless compute - Troubleshooting

[← Step 2: Create a job to run the JAR](<03_Step_2_Create_a_job_to_run_the_JAR.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create and run JARs on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Package Java or Scala code in a JAR and run it as a JAR task on serverless compute in a Lakeflow Job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table provides troubleshooting information for common exceptions.

| Exception | Cause | Fix |
| --- | --- | --- |
| `NoSuchMethodError` referencing a `scala.*` class | JAR compiled against Scala 2.12; serverless runs Scala 2.13 | Recompile with `scalaVersion := "2.13.16"`. Ensure every Scala dependency uses the `_2.13` cross-version suffix. |
| `NoClassDefFoundError: scala/...` | Scala 2.12 vs 2.13 mismatch | Recompile with `scalaVersion := "2.13.16"`. Ensure every Scala dependency uses the `_2.13` cross-version suffix. |
| `UnsupportedClassVersionError` (a class file version higher than 61) | Compiled with JDK 18 or higher; serverless runs JDK 17 | Use `<maven.compiler.release>17</maven.compiler.release>` (Maven) or `--release 17` (sbt / javac) |
| `NoClassDefFoundError: org/apache/spark/...` for an internal package (`catalyst`, `util`, `sql/util`, `sql/internal`, `api/java`, or `rdd`) | Spark internals or RDD API were used. These are not available on serverless. | Use the public Spark API (DataFrame/Dataset/SQL). See [limitations on serverless](#limitations). |
| `ClassNotFoundException` for a JDBC driver class (for example, `oracle.jdbc.OracleDriver`) | JDBC driver not on classpath | Use a [JDBC connection](<../../06_Data_guides/jdbc_connection/_index.md>) for the external database. |
| `ClassNotFoundException` for a third-party class (for example, `kotlin.jvm.internal.*`) | The library is not on the serverless classpath. | Add it to your JAR, or provide it as an additional JAR using the [serverless environment](<../../18_Compute/dependencies/_index.md>). |
| `UnsatisfiedLinkError` referencing a file under `/tmp/` | Native library included in JAR | Native libraries are not supported on serverless. Use a pure-Java equivalent, or run on classic compute. |
| `NoSuchMethodError` from a third-party library (Apache Commons, Guava, Jackson, etc.) | Your included version conflicts with the [version provided by serverless](#provided-libraries). | Use the provided version. Mark it `provided` in your build and don't include it in your JAR. |

## Next steps

- To learn more about JAR tasks, see [JAR task for jobs](<../jar.md>).
- To learn more about creating a compatible JAR, see [Create an Azure Databricks compatible JAR](<../jar_create/_index.md>).
- To learn more about creating and running jobs, see [Lakeflow Jobs](<../jobs.md>).
