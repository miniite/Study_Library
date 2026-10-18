---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/02_Build_locally"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Build locally

[← Requirements](<01_Requirements.md>) · [Build in a notebook →](<03_Build_in_a_notebook.md>) · section 2/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to build a fat JAR using a local development environment.

### Set up your environment

Install the required tools on your local machine. The following commands are for macOS. For other platforms, install JDK 17 and sbt (Scala) or Maven (Java) using your platform's package manager.

#### Scala

Install JDK 17 and sbt:

```bash
brew install openjdk@17
brew install sbt
```

Verify your installation:

```bash
java -version   # Should show Java 17
sbt --version   # Should show sbt version
```

#### Java

Install JDK 17 and Maven:

```bash
brew install openjdk@17
brew install maven
```

Verify your installation:

```bash
java -version   # Should show Java 17
mvn --version   # Should show Maven version
```

### Create your project

Set up a project in Scala or Java.

#### Scala

Create a new Scala project using `sbt`:

```bash
sbt new scala/scala-seed.g8
```

When prompted, enter a project name (for example, `my-udf-project`).

**Configure build.sbt**

Replace the contents of your `build.sbt` file with the following configuration:

```scala
scalaVersion := "2.13.16"

ThisBuild / organization := "com.example"

lazy val myUDF = (project in file("."))
  .settings(
    name := "my-udf"
  )
```

**Enable sbt-assembly plugin**

Create or edit `project/assembly.sbt` and add:

```scala
addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "2.0.0")
```

This plugin creates a fat JAR containing all your dependencies.

#### Java

Create a new Maven project using the quickstart archetype:

```bash
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=my-udf \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```

This command creates the standard Maven project structure with `src/main/java` and `src/test/java` directories.

**Configure pom.xml**

In the generated `pom.xml` file, within the `<project></project>` tags, add a `<properties>` block with the following configuration:

```xml
<properties>
  <maven.compiler.source>17</maven.compiler.source>
  <maven.compiler.target>17</maven.compiler.target>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

Also within the `<project></project>` tags, add a `<build>` block with the following configuration:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.5.0</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

The `maven-shade-plugin` creates a fat JAR containing all your dependencies.

### Write your UDF

When writing your UDF, refer to [Data types](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datatypes) for supported data types and [Language mappings](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datatypes#language-mappings) to see how Scala and Java types map to SQL types.

Your UDF handler must meet the following requirements:

- **Scala**: Define the handler as a method on an `object` (not a `class`). The `HANDLER` value resolves to a method on a Scala `object`.
- **Java**: Define the handler as a `public static` method.
- **Signature**: The method's parameter types, order, and return type must correspond to the argument list and `RETURNS` type in your `CREATE FUNCTION` statement.
- **Scalar only**: The handler must return a single scalar value. Table return types are not supported.
- **Self-contained**: The handler must operate only on its input arguments. It cannot use Spark APIs or depend on Spark core packages. See [Limitations](#limitations).

Note

For Scala, a handler with a primitive parameter type (such as `Int`) is skipped and returns `NULL` when any input argument is SQL `NULL`. To receive and handle `NULL` values, wrap the parameter in `Option`, such as `Option[Int]`.

#### Scala

Create a Scala object in `src/main/scala/com/example/MyUDF.scala` and define your UDF function.

**Basic example**

```scala
package com.example

object MyUDF {
  def addOne(x: Int): Int = x + 1
}
```

**Example with external dependency**

To use external libraries, add them to your `build.sbt` file:

```scala
scalaVersion := "2.13.16"

ThisBuild / organization := "com.example"

lazy val myUDF = (project in file("."))
  .settings(
    name := "currency-udf",
    libraryDependencies ++= Seq(
      "org.apache.commons" % "commons-lang3" % "3.12.0"
    )
  )
```

Then use the dependency in your UDF:

```scala
package com.example

import org.apache.commons.lang3.StringUtils

object CurrencyUDF {
  private val rates: Map[String, Double] = Map(
    "USD" -> 1.0,
    "EUR" -> 1.1,
    "GBP" -> 1.3,
    "JPY" -> 0.007
  )

  def convertToUSD(price: Double, currency: String): Double = {
    require(currency != null, "Currency must not be null")

    val normalizedCurrency = StringUtils.upperCase(currency)

    rates.get(normalizedCurrency) match {
      case Some(rate) => price * rate
      case None => throw new IllegalArgumentException(s"Unsupported currency: $currency")
    }
  }
}
```

Test your UDF with unit tests before deploying. See [Testing UDFs locally](#testing).

#### Java

Create a Java class in `src/main/java/com/example/MyUDF.java` and define your UDF as a public static method.

**Basic example**

```java
package com.example;

public class MyUDF {
    public static int addOne(int x) {
        return x + 1;
    }
}
```

**Example with external dependency**

To use external libraries, add them to the `<dependencies>` section of your `pom.xml` file:

```xml
<dependencies>
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.12.0</version>
    </dependency>
</dependencies>
```

Then use the dependency in your UDF:

```java
package com.example;

import org.apache.commons.lang3.StringUtils;
import java.util.Map;
import java.util.HashMap;

public class CurrencyUDF {
    private static final Map<String, Double> rates = new HashMap<>();

    static {
        rates.put("USD", 1.0);
        rates.put("EUR", 1.1);
        rates.put("GBP", 1.3);
        rates.put("JPY", 0.007);
    }

    public static double convertToUSD(double price, String currency) {
        if (currency == null) {
            throw new IllegalArgumentException("Currency must not be null");
        }

        String normalizedCurrency = StringUtils.upperCase(currency);

        if (!rates.containsKey(normalizedCurrency)) {
            throw new IllegalArgumentException("Unsupported currency: " + currency);
        }

        return price * rates.get(normalizedCurrency);
    }
}
```

Test your UDF with unit tests before deploying. See [Testing UDFs locally](#testing).

Note

Your UDF runs in an isolated sandbox with no active Spark session, so it cannot use Spark APIs from within the function body. For example, you cannot create or operate on DataFrames or Datasets, run `spark.sql(...)`, or access `SparkSession` or `SparkContext`. The UDF must be self-contained logic over its input arguments. It also cannot depend on Spark core packages.

### Build your fat JAR

Build your project to create a fat JAR containing all dependencies.

#### Scala

From your project root directory, run:

```bash
sbt clean assembly
```

The fat JAR is created in `target/scala-2.13/` with a name like `my-udf-assembly-0.1.0-SNAPSHOT.jar`.

#### Java

From your project root directory, run:

```bash
mvn clean package
```

The fat JAR is created in `target/` with a name like `my-udf-1.0-SNAPSHOT.jar`.

### Upload your JAR to a Unity Catalog volume

If you don't already have a [Unity Catalog volume](<../../06_Data_guides/volumes/_index.md>), create one:

```sql
CREATE VOLUME IF NOT EXISTS my_catalog.my_schema.udf_jars
COMMENT 'Storage for UDF JAR files';
```

If the [caller permission requirements](<../unity_catalog/_index.md>) for the selected environment version require `READ VOLUME`, grant it on the volume:

```sql
GRANT READ VOLUME ON VOLUME my_catalog.my_schema.udf_jars TO `user@example.com`;
```

Upload your JAR file to the volume using [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>):

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. Select the catalog, then select the schema that contains your volume.
3. Click the volume name.
4. Click **Upload to this volume** and select your JAR file.
5. Click **Upload**.
6. After the upload completes, click the name of your JAR file.
7. Click **Copy path** to copy the volume path to your clipboard. For example, `/Volumes/my_catalog/my_schema/udf_jars/my-udf-assembly-0.1.0-SNAPSHOT.jar` (Scala) or `/Volumes/my_catalog/my_schema/udf_jars/my-udf-1.0-SNAPSHOT.jar` (Java). You need this path when you [register the UDF](#register-your-udf-in-uc).
