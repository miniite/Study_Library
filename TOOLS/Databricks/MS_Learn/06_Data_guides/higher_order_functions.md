---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/higher_order_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/semi-structured/higher-order-functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Higher-order functions

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/higher-order-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Azure Databricks optimizes the performance of higher-order and build-in functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/semi-structured/higher-order-functions](https://learn.microsoft.com/en-us/azure/databricks/semi-structured/higher-order-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides dedicated primitives for manipulating arrays in Apache Spark SQL. These primitives make working with arrays easier and more concise and don't require large amounts of boilerplate code. The primitives revolve around two functional programming constructs: higher-order functions and anonymous (lambda) functions. These work together to allow you to define functions that manipulate arrays in SQL.

## Introduction

A *higher-order function* takes an array, implements how that array is processed, and dictates the computation result. It delegates to a *lambda function* how to process each item in the array.

The following notebooks introduce you to these functions.

#### Higher-order functions tutorial Python notebook

[Get notebook](https://docs.databricks.com/notebooks/source/higher-order-functions-tutorial-python.html)

#### Introduction to higher-order functions notebook

[Get notebook](https://docs.databricks.com/notebooks/source/higher-order-functions.html)

## Apache Spark built-in functions

Apache Spark has built-in functions for manipulating complex types, such as array types, including higher-order functions.

The following notebook illustrates Apache Spark built-in functions.

#### Apache Spark built-in functions notebook

[Get notebook](https://docs.databricks.com/notebooks/source/apache-spark-functions.html)
