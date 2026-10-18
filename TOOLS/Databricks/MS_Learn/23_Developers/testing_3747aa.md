---
id: "TOOLS/Databricks/MS_Learn/23_Developers/testing_3747aa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Testing for Databricks Connect for Scala

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/testing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to test functions that use Databricks Connect for Scala by using ScalaTest.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/testing](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article describes how to run tests using ScalaTest with Databricks Connect for Databricks Runtime 13.3 LTS and above. To install Databricks Connect for Scala, see [Install Databricks Connect for Scala](<install_be563c.md>).

To get started with ScalaTest and run it locally, see [Getting started](https://www.scalatest.org/user_guide) in the ScalaTest documentation.

For example, given the following file `src/main/scala/NYCTaxiFunctions.scala` containing a `getSpark` function that returns a `SparkSession` instance and a `getTaxis` function that returns a `DataFrame` representing the `trips` table in the `samples` catalog's `nyctaxi` schema:

`NYCTaxiFunctions.scala`:

```scala
package org.example.application

import com.databricks.connect.DatabricksSession
import org.apache.spark.sql.{DataFrame, SparkSession}

class NYCTaxiFunctions {
  def getSpark: SparkSession = {
    DatabricksSession.builder().getOrCreate()
  }

  def getTaxis: DataFrame = {
    val spark = getSpark
    spark.read.table("samples.nyctaxi.trips")
  }
}
```

And given the following file `src/main/scala/Main.scala` that calls these `getSpark` and `getTaxis` functions:

`Main.scala`:

```scala
package org.example.application

object Main {
  def main(args: Array[String]): Unit = {
    val nycTaxiFunctions = new NYCTaxiFunctions()
    val df = nycTaxiFunctions.getTaxis

    df.show(5)
  }
}
```

The following file `src/test/scala/NYCTaxiFunctionsTest.scala` tests whether the `getSpark` function returns a `SparkSession` instance and whether the `getTaxis` function returns a `DataFrame` that contains at least one row of data:

`NYCTaxiFunctionsTest.scala`:

```scala
package org.example.application

import org.apache.spark.sql.SparkSession
import org.scalatest.flatspec.AnyFlatSpec
import org.scalatest.matchers.should.Matchers

class SparkSessionTypeTest extends AnyFlatSpec with Matchers {
  "The session" should "be of type SparkSession" in {
    val nycTaxiFunctions = new NYCTaxiFunctions()
    val spark = nycTaxiFunctions.getSpark
    spark shouldBe a [SparkSession]
  }
}

class GetTaxisRowCountTest extends AnyFlatSpec with Matchers {
  "The DataFrame" should "have at least one row" in {
    val nycTaxiFunctions = new NYCTaxiFunctions()
    val df = nycTaxiFunctions.getTaxis
    df.count() should be > (0L)
  }
}
```

To run these tests, see [ScalaTest quick start](https://www.scalatest.org/quick_start) or your IDE's documentation. For example, for IntelliJ IDEA, see [Test Scala applications](https://www.jetbrains.com/help/idea/run-debug-and-test-scala.html#test_scala_app) in the IntelliJ IDEA documentation.
