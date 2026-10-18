---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_344b6f/05_Register_a_Java_UDF_from_a_JAR"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session-scoped Scala and Java UDFs - Register a Java UDF from a JAR

[← Files with UDF](<04_Files_with_UDF.md>) · [Evaluation order and null checking →](<06_Evaluation_order_and_null_checking.md>) · section 5/6 of [Session-scoped Scala and Java UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Create session-scoped Scala and Java UDFs in Azure Databricks, including inline Scala UDFs, Java UDFs from JARs, and null-handling best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala](https://learn.microsoft.com/en-us/azure/databricks/udf/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Package a UDF as a JAR, add it to your session with `spark.addArtifact`, and register the UDF class with `spark.udf.registerJavaFunction`.

Note

Supported on standard access mode and serverless compute in Databricks Runtime 18 LTS or above. The registered function is session-scoped and is not registered in Unity Catalog.

The following steps walk through creating a project, writing a UDF class, building a fat JAR, and registering it.

### Step 1: Create your project

Set up a project in Scala or Java.

#### Scala

Create a new Scala project using `sbt`:

```bash
sbt new scala/scala-seed.g8
```

Replace the contents of your `build.sbt` file with the following. Set `scalaVersion` and the `spark-sql` version to match your compute:

```scala
scalaVersion := "2.13.16"

ThisBuild / organization := "com.example"

lazy val myUDF = (project in file("."))
  .settings(
    name := "my-udf",
    libraryDependencies += "org.apache.spark" %% "spark-sql" % "4.0.0" % "provided"
  )
```

Enable the sbt-assembly plugin to build a fat JAR. Create or edit `project/assembly.sbt` and add:

```scala
addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "2.0.0")
```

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

In the generated `pom.xml`, within the `<project></project>` tags, add a `<properties>` block and configure the `maven-shade-plugin` to build a fat JAR:

```xml
<properties>
  <maven.compiler.source>17</maven.compiler.source>
  <maven.compiler.target>17</maven.compiler.target>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>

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

### Step 2: Write your UDF class

Your UDF class must implement one of the `org.apache.spark.sql.api.java.UDF` interfaces (`UDF1` through `UDF22`), where the number indicates how many input arguments the UDF takes. Implement the `call()` method with your logic.

The handler must be a Java class. `spark.udf.registerJavaFunction` loads the class by reflection, so it must be a top-level (or `static` nested) public class with a public no-arg constructor. A Scala `class` or `object` does not satisfy this requirement and fails at call time. You can build the JAR with sbt, but the UDF class itself must be written in Java.

Create `src/main/java/com/example/MyIntegerUDF.java`:

```java
package com.example;

import org.apache.spark.sql.api.java.UDF1;

public class MyIntegerUDF implements UDF1<Integer, Integer> {
  @Override
  public Integer call(Integer x) {
    return x + 1;
  }
}
```

### Step 3: Build your fat JAR

Package your compiled UDF into a fat JAR.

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

### Step 4: Upload your JAR to a Unity Catalog volume

Upload the JAR to a [Unity Catalog volume](<../../06_Data_guides/volumes/_index.md>) so your compute can access it. If you don't already have a volume, create one:

```sql
CREATE VOLUME IF NOT EXISTS my_catalog.my_schema.udf_jars
COMMENT 'Storage for UDF JAR files';
```

Upload your JAR file to the volume using [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>):

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. Select the catalog, then select the schema that contains your volume.
3. Click the volume name.
4. Click **Upload to this volume** and select your JAR file.
5. Click **Upload**.
6. After the upload completes, click the name of your JAR file, then click **Copy path** to copy the volume path. For example, `/Volumes/my_catalog/my_schema/udf_jars/my-udf-assembly-0.1.0-SNAPSHOT.jar`. You need this path in the next step.

### Step 5: Register and call the UDF

Add the JAR to your session using its volume path, register the UDF class, and call it from Spark SQL:

```python
# Add the JAR containing your UDF class to the session
spark.addArtifact("/Volumes/my_catalog/my_schema/udf_jars/my-udf-assembly-0.1.0-SNAPSHOT.jar")

# Register the UDF class, providing the SQL function name,
# the fully qualified class name, and the return type
from pyspark.sql.types import IntegerType

spark.udf.registerJavaFunction(
    "my_udf",
    "com.example.MyIntegerUDF",
    IntegerType(),
)

# Call the UDF from Spark SQL
spark.sql("SELECT my_udf(21)").show()
```

On serverless and standard access mode compute, you must pass an explicit return type. Omitting the return type fails with `UC_COMMAND_NOT_SUPPORTED_IN_SHARED_ACCESS_MODE`. User-defined aggregate functions (UDAFs) are not supported with `registerJavaFunction`.

The query returns the UDF output, confirming that the function is registered and callable:

```output
+----------+
| my_udf(21)|
+----------+
|        22|
+----------+
```
