---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/14_Use_Databricks_Connect_Spark_shell"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - Spark shell

[← Use Databricks Connect - SBT](<13_Use_Databricks_Connect_SBT.md>) · [Code examples →](<15_Code_examples.md>) · section 14/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

To use Databricks Connect with the Spark shell and Python or Scala, follow these instructions.

1. With your virtual environment activated, make sure that the `databricks-connect test` command ran successfully in [Set up the client](#set-up-legacy).
2. With your virtual environment activated, start the Spark shell. For Python, run the `pyspark` command. For Scala, run the `spark-shell` command.

   ```bash
   # For Python:
   pyspark
   ```

   ```bash
   # For Scala:
   spark-shell
   ```
3. The Spark shell appears, for example for Python:

   ```
   Python 3... (v3...)
   [Clang 6... (clang-6...)] on darwin
   Type "help", "copyright", "credits" or "license" for more information.
   Setting default log level to "WARN".
   To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
   ../../.. ..:..:.. WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
   Welcome to
          ____              __
        / __/__  ___ _____/ /__
       _\ \/ _ \/ _ `/ __/  '_/
      /__ / .__/\_,_/_/ /_/\_\   version 3....
         /_/

   Using Python version 3... (v3...)
   Spark context Web UI available at http://...:...
   Spark context available as 'sc' (master = local[*], app id = local-...).
   SparkSession available as 'spark'.
   >>>
   ```

   For Scala:

   ```
   Setting default log level to "WARN".
   To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
   ../../.. ..:..:.. WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
   Spark context Web UI available at http://...
   Spark context available as 'sc' (master = local[*], app id = local-...).
   Spark session available as 'spark'.
   Welcome to
         ____              __
        / __/__  ___ _____/ /__
       _\ \/ _ \/ _ `/ __/  '_/
      /___/ .__/\_,_/_/ /_/\_\   version 3...
         /_/

   Using Scala version 2... (OpenJDK 64-Bit Server VM, Java 1.8...)
   Type in expressions to have them evaluated.
   Type :help for more information.

   scala>
   ```
4. Refer to [Interactive Analysis with the Spark Shell](https://spark.apache.org/docs/latest/quick-start.html#interactive-analysis-with-the-spark-shell) for information about how to use the Spark shell with Python or Scala to run commands on your cluster.

   Use the built-in `spark` variable to represent the `SparkSession` on your running cluster, for example for Python:

   ```
   >>> df = spark.read.table("samples.nyctaxi.trips")
   >>> df.show(5)
   +--------------------+---------------------+-------------+-----------+----------+-----------+
   |tpep_pickup_datetime|tpep_dropoff_datetime|trip_distance|fare_amount|pickup_zip|dropoff_zip|
   +--------------------+---------------------+-------------+-----------+----------+-----------+
   | 2016-02-14 16:52:13|  2016-02-14 17:16:04|         4.94|       19.0|     10282|      10171|
   | 2016-02-04 18:44:19|  2016-02-04 18:46:00|         0.28|        3.5|     10110|      10110|
   | 2016-02-17 17:13:57|  2016-02-17 17:17:55|          0.7|        5.0|     10103|      10023|
   | 2016-02-18 10:36:07|  2016-02-18 10:41:45|          0.8|        6.0|     10022|      10017|
   | 2016-02-22 14:14:41|  2016-02-22 14:31:52|         4.51|       17.0|     10110|      10282|
   +--------------------+---------------------+-------------+-----------+----------+-----------+
   only showing top 5 rows
   ```

   For Scala:

   ```
   >>> val df = spark.read.table("samples.nyctaxi.trips")
   >>> df.show(5)
   +--------------------+---------------------+-------------+-----------+----------+-----------+
   |tpep_pickup_datetime|tpep_dropoff_datetime|trip_distance|fare_amount|pickup_zip|dropoff_zip|
   +--------------------+---------------------+-------------+-----------+----------+-----------+
   | 2016-02-14 16:52:13|  2016-02-14 17:16:04|         4.94|       19.0|     10282|      10171|
   | 2016-02-04 18:44:19|  2016-02-04 18:46:00|         0.28|        3.5|     10110|      10110|
   | 2016-02-17 17:13:57|  2016-02-17 17:17:55|          0.7|        5.0|     10103|      10023|
   | 2016-02-18 10:36:07|  2016-02-18 10:41:45|          0.8|        6.0|     10022|      10017|
   | 2016-02-22 14:14:41|  2016-02-22 14:31:52|         4.51|       17.0|     10110|      10282|
   +--------------------+---------------------+-------------+-----------+----------+-----------+
   only showing top 5 rows
   ```
5. To stop the Spark shell, press `Ctrl + d` or `Ctrl + z`, or run the command `quit()` or `exit()` for Python or `:q` or `:quit` for Scala.
