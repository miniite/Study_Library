---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/07_Performance_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Performance optimization

[← Governance and sharing](<06_Governance_and_sharing.md>) · [Best practices →](<08_Best_practices.md>) · section 7/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Cold start latency

The first UDF call in a session initializes the isolated sandbox, which adds latency. Subsequent calls in the same session are faster. Account for this when benchmarking or designing latency-sensitive workloads.

### Caching expensive computations

If your UDF performs expensive initialization or computation, cache the result to compute it only once.

#### Scala

Use a `val` field in the Scala object to cache the result:

```scala
package example

object CachedUDF {
  // Computed once and cached
  val expensiveData: Map[String, Double] = {
    // Load data from somewhere expensive
    Map("key1" -> 1.0, "key2" -> 2.0)
  }

  def lookup(key: String): Double = {
    expensiveData.getOrElse(key, 0.0)
  }
}
```

#### Java

Use a `static` field with a static initializer block to cache the result:

```java
package example;

import java.util.Map;
import java.util.HashMap;

public class CachedUDF {
    // Computed once and cached
    private static Map<String, Double> expensiveData;

    static {
        // Load data from somewhere expensive
        expensiveData = new HashMap<>();
        expensiveData.put("key1", 1.0);
        expensiveData.put("key2", 2.0);
    }

    public static double lookup(String key) {
        return expensiveData.getOrDefault(key, 0.0);
    }
}
```

### Use DETERMINISTIC when appropriate

Mark your UDF as `DETERMINISTIC` if it always produces the same output for the same input. This allows the query optimizer to cache results and improve performance.

## Limitations

- Only scalar UDFs are supported. User-defined aggregate functions (UDAFs) and user-defined table functions (UDTFs) are not supported.
- UDFs run in an isolated sandbox with no active Spark session. Spark APIs (`SparkSession`, `SparkContext`, `spark.sql(...)`, DataFrame and Dataset operations) are not available.
- UDFs cannot depend on Spark core packages.
- UDFs do not have access to workspace files or Unity Catalog volumes at runtime.
