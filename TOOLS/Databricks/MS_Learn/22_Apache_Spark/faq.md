---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/faq"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/faq"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apache Spark on Azure Databricks

**Learn page** · `faq` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/spark/faq)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Apache Spark on the Azure Databricks Data + AI Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/faq](https://learn.microsoft.com/en-us/azure/databricks/spark/faq); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apache Spark is at the heart of the Azure Databricks Data + AI Platform and is the technology powering compute clusters and SQL warehouses. Azure Databricks is an optimized platform for Apache Spark that provides an efficient and simple platform for running Apache Spark workloads.

## What is the relationship of Apache Spark to Azure Databricks?

The Databricks company was founded by the original creators of Apache Spark. As an open source software project, Apache Spark has [committers from many top companies](https://spark.apache.org/committers.html), including Databricks.

Databricks continues to develop and release features to Apache Spark. The Databricks Runtime, which powers Azure Databricks, includes additional optimizations and proprietary features that build on and extend Apache Spark, including [Photon](<../18_Compute/photon.md>), an optimized execution layer that can be used in conjunction with Spark. Databricks Photon is designed to work with and improve the performance of Apache Spark workloads. Photon enhances Spark's performance by vectorizing queries and other operations, allowing for faster execution of SQL and DataFrame API operations.

## How is Databricks optimized for Apache Spark?

In Apache Spark, all operations are defined as either transformations or actions.

- **Transformations**: add some processing logic to the plan. Examples include reading data, joins, aggregations, and type casting.
- **Actions**: trigger processing logic to evaluate and output a result. Examples include writes, displaying or previewing results, manual caching, or getting the count of rows.

Apache Spark uses a *lazy execution* model, meaning that none of the logic defined by a collection of operations are evaluated until an action is triggered. To avoid unnecessary evaluation of logic, only use actions to save results back to a target table.

Because actions represent a processing bottleneck for optimizing logic, Azure Databricks has added numerous optimizations on top of those already present in Apache Spark to ensure optimal logic execution. These optimizations consider all transformations triggered by a given action at once and find the optimal plan based on the physical layout of the data. Manually caching data or returning preview results in production pipelines can interrupt these optimizations and lead to increases in cost and latency.

## How does Apache Spark work on Azure Databricks?

When you deploy a compute cluster or SQL warehouse on Azure Databricks, Apache Spark is configured and deployed to virtual machines. You don't need to configure or initialize a Spark context or Spark session, as these are managed for you by Azure Databricks.

## Can I use Azure Databricks without using Apache Spark?

Yes. Azure Databricks supports a variety of workloads and includes open source libraries in the Databricks Runtime. Databricks SQL uses [Photon](<../18_Compute/photon.md>) under the hood, but end users may use Spark SQL syntax to create and query database objects with Photon.

Databricks Runtime for Machine Learning is optimized for ML workloads, and many data scientists use primary open source libraries like TensorFlow and SciKit Learn while working on Azure Databricks. You can use [jobs](<../07_Data_Engineering/jobs.md>) to schedule arbitrary workloads against compute resources deployed and managed by Azure Databricks.

## Why use Apache Spark on Azure Databricks?

The Databricks platform provides a secure, collaborative environment for developing and deploying enterprise solutions that scale with your business. Databricks employees include many of the world's most knowledgeable Apache Spark maintainers and users. The company continuously develops and releases new optimizations to ensure users can access the fastest environment for running Apache Spark.

## How can I learn more about using Apache Spark on Azure Databricks?

To get started with Apache Spark on Azure Databricks, dive right in! The Apache Spark DataFrames tutorial walks through loading and transforming data in Python, R, or Scala. See [Tutorial: Load and transform data using Apache Spark DataFrames](<dataframes/_index.md>). For other guides and links to additional information, see [Apache Spark on Azure Databricks](<faq.md>).

For additional information on Python, R, and Scala language support in Spark, see [PySpark on Azure Databricks](<pyspark.md>), [sparklyr](<sparklyr.md>), and [Azure Databricks for Scala developers](<../23_Developers/scala.md>), as well as in [Reference for Apache Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/reference/spark).
