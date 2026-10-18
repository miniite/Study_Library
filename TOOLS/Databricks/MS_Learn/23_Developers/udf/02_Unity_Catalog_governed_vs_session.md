---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf/02_Unity_Catalog_governed_vs_session"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are user-defined functions (UDFs)? - Unity Catalog governed vs. session scoped UDFs

[← When to use a UDF vs. Apache Spark function? + Understand UDF types](<01_When_to_use_a_UDF_vs_Apache_Spark.md>) · [Performance considerations →](<03_Performance_considerations.md>) · section 2/3 of [What are user-defined functions (UDFs)?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about user-defined functions supported by Azure Databricks and their strengths and limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/](https://learn.microsoft.com/en-us/azure/databricks/udf/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog persists Unity Catalog governed UDFs for improved governance, reuse, and discoverability. You define session-scoped UDFs in a notebook or job, scoped to the current SparkSession. You can define and access session-scoped UDFs using SQL, Python, or Scala.

Use the following table to decide between the two categories, then see the cheat sheets that follow for the specific UDF types in each.

| Consideration | Unity Catalog governed UDFs | Session-scoped UDFs |
| --- | --- | --- |
| Best for | Sharing functions securely across teams, notebooks, jobs, and pro and serverless SQL warehouses. | Quick, iterative development within a single notebook or job. |
| Languages | SQL, Python, Scala, and Java. | SQL, Python, and Scala. |
| Governance and sharing | Governed by Unity Catalog permissions and discoverable in Catalog Explorer. | Scoped to the current SparkSession. Not governed or shared. |
| Persistence | Persisted in Unity Catalog and reusable across sessions. | Exist only for the current session. |

### Unity Catalog governed UDFs cheat sheet

Unity Catalog governed UDFs allow custom functions to be defined, used, securely shared, and governed across computing environments. See [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../unity_catalog/_index.md>).

| UDF type | Supported compute | Description |
| --- | --- | --- |
| Unity Catalog Python UDF | - Serverless notebooks and jobs - Classic compute with standard access mode (Databricks Runtime 13.3 LTS and above) - SQL warehouse (serverless and pro) - Lakeflow pipelines (classic and serverless) | Define a UDF in Python and register it in Unity Catalog for governance. Scalar UDFs operate on a single row and return a single result value for each row. |
| Batch Unity Catalog Python UDF | - Serverless notebooks and jobs - Classic compute with standard access mode (Databricks Runtime 16.3 and above) - SQL warehouse (serverless and pro) | Define a UDF in Python and register it in Unity Catalog for governance. Batch operations on multiple values and return multiple values. Reduces overhead of row-by-row operations for large-scale data processing. |
| Unity Catalog Python UDTF | - Serverless notebooks and jobs - Classic compute with standard access mode (Databricks Runtime 17.1 and above) - SQL warehouse (serverless and pro) | Define a UDTF in Python and register it in Unity Catalog for governance. A UDTF takes one or more input arguments and returns multiple rows (and possibly multiple columns) for each input row. |
| Unity Catalog Scala or Java UDF | - Serverless notebooks and jobs - Classic compute (standard access and dedicated access mode) - SQL warehouses (serverless and pro) - Spark Declarative Pipelines on Lakeflow (classic and serverless) | Define a UDF in Scala or Java and register it in Unity Catalog for governance. Scalar UDFs operate on a single row and return a single result value for each row. Requires Scala 2.13.16, JDK 17, and Environment Version 4. |

### Session scoped UDFs cheat sheet for user-isolated compute

You define session-scoped UDFs in a notebook or job, scoped to the current SparkSession. You can define and access session-scoped UDFs using SQL, Python, or Scala.

| UDF type | Supported compute | Description |
| --- | --- | --- |
| Python scalar | - Serverless notebooks and jobs - Classic compute with standard access mode (Databricks Runtime 13.3 LTS and above) - Lakeflow pipelines (classic and serverless) | Scalar UDFs operate on a single row and return a single result value for each row. |
| Python non-scalar | - Serverless notebooks and jobs - Classic compute with standard access mode (Databricks Runtime 14.3 LTS and above) - Lakeflow pipelines (classic and serverless) | Non-scalar UDFs include `pandas_udf`, `mapInPandas`, `mapInArrow`, `applyInPandas`. Pandas UDFs use Apache Arrow to transfer data and pandas to work with the data. Pandas UDFs support vectorized operations that can vastly increase performance over row-by-row scalar UDFs. |
| Python UDTFs | - Serverless notebooks and jobs - Classic compute with standard access mode (Databricks Runtime 14.3 LTS and above) - Lakeflow pipelines (classic and serverless) | A UDTF takes one or more input arguments and returns multiple rows (and possibly multiple columns) for each input row. |
| Session-scoped Scala scalar UDFs | - Serverless JAR jobs (environment version 4 or above) - Classic compute with standard access mode (Databricks Runtime 13.3 LTS and above) | Scalar UDFs operate on a single row and return a single result value for each row. See [Register a function as a UDF](<../scala_344b6f/02_Requirements.md#register-a-function-as-a-udf>). |
| Scala or Java UDF from a JAR | - Serverless JAR jobs (environment version 4 or above) - Classic compute with standard access mode (Databricks Runtime 18 LTS and above) | Register a precompiled UDF class from a JAR using `spark.udf.registerJavaFunction`. See [Register a Java UDF from a JAR](<../scala_344b6f/05_Register_a_Java_UDF_from_a_JAR.md#register-a-java-udf-from-a-jar>) and [Create and run JARs on serverless compute](<../../07_Data_Engineering/use_jars_in_workflows/_index.md>). |
| Scala UDAFs | - Classic compute with dedicated access mode (Databricks Runtime 14.2 LTS and above) | UDAFs operate on multiple rows and return a single aggregated result. |
