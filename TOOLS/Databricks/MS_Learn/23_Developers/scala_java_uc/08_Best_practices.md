---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/08_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Best practices

[← Performance optimization](<07_Performance_optimization.md>) · [overview ↑](<_index.md>) · section 8/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends the following practices:

- Version your JAR files. For example, `my-udf-0.1.0.jar`, `my-udf-0.2.0.jar`.
- Validate SQL type mappings before deployment. See [Language mappings](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datatypes#language-mappings).
- Grant `EXECUTE` only to users who need to run the UDF. Use group ownership for UDFs shared across teams.

### Testing UDFs locally

Test your UDF with unit tests before deploying to production.

#### Scala

To test `src/main/scala/example/MyUDF.scala`, create a test file in `src/test/scala/example/MyUDFTest.scala`:

```scala
package example

import org.scalatest.funsuite.AnyFunSuite

class MyUDFTest extends AnyFunSuite {
  test("addOne should add 1 to input") {
    assert(MyUDF.addOne(5) == 6)
  }

  test("addOne should handle negative numbers") {
    assert(MyUDF.addOne(-1) == 0)
  }
}
```

Add the test dependency to `build.sbt`:

```scala
libraryDependencies += "org.scalatest" %% "scalatest" % "3.2.15" % Test
```

To run the tests:

```bash
sbt test
```

#### Java

To test `src/main/java/com/example/MyUDF.java`, create a test file in `src/test/java/com/example/MyUDFTest.java`:

```java
package com.example;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class MyUDFTest {
    @Test
    public void testAddOne() {
        assertEquals(6, MyUDF.addOne(5));
    }

    @Test
    public void testAddOneWithNegativeNumbers() {
        assertEquals(0, MyUDF.addOne(-1));
    }
}
```

Add the JUnit dependency to the `<dependencies>` section of your `pom.xml`:

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.0</version>
    <scope>test</scope>
</dependency>
```

To run the tests:

```bash
mvn test
```

## Additional resources

- [Session-scoped Scala and Java UDFs](<../scala_344b6f/_index.md>)
- [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../unity_catalog/_index.md>)
- [What are user-defined functions (UDFs)?](<../udf/_index.md>)
- [Data types](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datatypes)
- [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>)
