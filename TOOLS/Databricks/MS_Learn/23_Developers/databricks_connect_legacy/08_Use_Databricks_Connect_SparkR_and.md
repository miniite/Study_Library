---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/08_Use_Databricks_Connect_SparkR_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - SparkR and RStudio Desktop

[← Use Databricks Connect - PyCharm](<07_Use_Databricks_Connect_PyCharm.md>) · [Use Databricks Connect - sparklyr and RStudio Desktop →](<09_Use_Databricks_Connect_sparklyr_an.md>) · section 8/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

To use Databricks Connect with SparkR and RStudio Desktop, do the following:

1. Download and unpack the [open source Spark](https://spark.apache.org/downloads.html) distribution onto your development machine. Choose the same version as in your Azure Databricks cluster (Hadoop 2.7).
2. Run `databricks-connect get-jar-dir`. This command returns a path like `/usr/local/lib/python3.5/dist-packages/pyspark/jars`. Copy the file path of *one directory above* the JAR directory file path, for example, `/usr/local/lib/python3.5/dist-packages/pyspark`, which is the `SPARK_HOME` directory.
3. Configure the Spark lib path and Spark home by adding them to the top of your R script. Set `<spark-lib-path>` to the directory where you unpacked the open source Spark package in step 1. Set `<spark-home-path>` to the Databricks Connect directory from step 2.

   ```r
   # Point to the OSS package path, e.g., /path/to/.../spark-2.4.0-bin-hadoop2.7
   library(SparkR, lib.loc = .libPaths(c(file.path('<spark-lib-path>', 'R', 'lib'), .libPaths())))

   # Point to the Databricks Connect PySpark installation, e.g., /path/to/.../pyspark
   Sys.setenv(SPARK_HOME = "<spark-home-path>")
   ```
4. Initiate a Spark session and start running SparkR commands.

   ```r
   sparkR.session()

   df <- as.DataFrame(faithful)
   head(df)

   df1 <- dapply(df, function(x) { x }, schema(df))
   collect(df1)
   ```
