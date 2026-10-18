---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/jar_create/02_Project_setup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure Databricks compatible JAR - Project setup

[← Compute architecture + Find your JDK, Scala, and Spark versions](<01_Compute_architecture_Find_your_JDK.md>) · [Code requirements →](<03_Code_requirements.md>) · section 2/4 of [Create an Azure Databricks compatible JAR](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create a Azure Databricks-compatible JAR for Lakeflow Jobs: match JDK, Scala, and Spark versions, use the Databricks Spark session, and allowlist the JAR.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you know your version requirements, configure your build files and package your JAR.

### Set JDK and Scala versions

Configure your build file to use the correct JDK and Scala versions. The following examples show the versions for Databricks Runtime 17.3 LTS and [serverless environment version 4](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/four).

#### Sbt

In `build.sbt`:

```scala
scalaVersion := "2.13.16"

javacOptions ++= Seq("-source", "17", "-target", "17")
```

#### Maven

In `pom.xml`:

```xml
<properties>
  <scala.version>2.13.16</scala.version>
  <scala.binary.version>2.13</scala.binary.version>
  <maven.compiler.source>17</maven.compiler.source>
  <maven.compiler.target>17</maven.compiler.target>
</properties>
```

### Spark dependencies

Add a Spark dependency to access Spark APIs without packaging Spark in your JAR.

#### Serverless

**Use Databricks Connect**

Add a dependency on Databricks Connect (recommended). The Databricks Connect version must match the Databricks Connect version in your [serverless environment](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/). Mark it as `provided` because it's included in the runtime. Don't include Apache Spark dependencies like `spark-core` or other `org.apache.spark` artifacts in your build file. Databricks Connect has all necessary Spark APIs.

Maven `pom.xml`:

```xml
<dependency>
  <groupId>com.databricks</groupId>
  <artifactId>databricks-connect_2.13</artifactId>
  <version>17.3.2</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "com.databricks" %% "databricks-connect" % "17.3.+" % "provided"
```

**Alternative: spark-sql-api**

You can compile against `spark-sql-api` instead of Databricks Connect, but Databricks recommends using Databricks Connect because the Spark APIs running on serverless compute can differ slightly from open-source Spark. These libraries are included in the runtime, so mark them as `provided`.

Maven `pom.xml`:

```xml
<dependency>
  <groupId>org.apache.spark</groupId>
  <artifactId>spark-sql-api</artifactId>
  <version>4.0.1</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "org.apache.spark" %% "spark-sql-api" % "4.0.1" % "provided"
```

#### Standard access mode

**Use Databricks Connect**

Add a dependency on Databricks Connect (recommended). The Databricks Connect version must match the major and minor Databricks Runtime version of your cluster (for example, Databricks Runtime 17.3 → databricks-connect 17.x). Mark it as `provided` because it's included in the runtime. Don't include Apache Spark dependencies like `spark-core` or other `org.apache.spark` artifacts in your build file. Databricks Connect has all necessary Spark APIs.

Maven `pom.xml`:

```xml
<dependency>
  <groupId>com.databricks</groupId>
  <artifactId>databricks-connect_2.13</artifactId>
  <version>17.3.2</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "com.databricks" %% "databricks-connect" % "17.3.+" % "provided"
```

**Alternative: spark-sql-api**

You can compile against `spark-sql-api` instead of Databricks Connect, but Databricks recommends using Databricks Connect because the Spark APIs running on serverless compute might differ slightly from open-source Spark. These libraries are included in the runtime, so mark them as `provided`.

Maven `pom.xml`:

```xml
<dependency>
  <groupId>org.apache.spark</groupId>
  <artifactId>spark-sql-api</artifactId>
  <version>4.0.1</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "org.apache.spark" %% "spark-sql-api" % "4.0.1" % "provided"
```

#### Dedicated access mode

**Use Databricks Connect or Spark APIs**

Add a dependency on Databricks Connect (recommended) or compile against Spark libraries with scope `provided`.

Option 1: **databricks-connect (recommended)**

Mark it as `provided` because it's included in the runtime.

Maven `pom.xml`:

```xml
<dependency>
  <groupId>com.databricks</groupId>
  <artifactId>databricks-connect_2.13</artifactId>
  <version>17.3.2</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "com.databricks" %% "databricks-connect" % "17.3.+" % "provided"
```

Option 2: **spark-sql-api**

You can compile against `spark-sql-api`, but this isn't recommended because the version on Databricks might differ slightly. These libraries are included in the runtime, so mark them as `provided`.

Maven `pom.xml`:

```xml
<dependency>
  <groupId>org.apache.spark</groupId>
  <artifactId>spark-sql-api</artifactId>
  <version>4.0.1</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "org.apache.spark" %% "spark-sql-api" % "4.0.1" % "provided"
```

Option 3: **Other Spark libraries**

You can use any Apache Spark library (for example, `spark-core` or `spark-sql`) with scope `provided`, as long as the version matches the Spark version running on your cluster. Find your cluster's Spark version in the **System environment** section of the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

### Application dependencies

Add your application's required libraries to your build file. How you manage these depends on your compute type:

#### Serverless

Serverless compute provides Databricks Connect and a limited set of dependencies ([see release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/)). Package all other libraries in your JAR using [sbt-assembly](https://github.com/sbt/sbt-assembly) or [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/), or add them to your [serverless environment](<../../18_Compute/dependencies/_index.md>).

For example, to package a library in your JAR:

Maven `pom.xml`:

```xml
<dependency>
  <groupId>io.circe</groupId>
  <artifactId>circe-core_2.13</artifactId>
  <version>0.14.10</version>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "io.circe" %% "circe-core" % "0.14.10"
```

#### Standard access mode

The Databricks Runtime includes many common libraries beyond Spark. Find the complete list of provided libraries and versions in the **System Environment** section of the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for your Databricks Runtime version (for example, [Databricks Runtime 17.3 LTS](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/17.3lts#system-environment)).

For libraries provided by Databricks Runtime, add them as dependencies with scope `provided`. For example, in Databricks Runtime 17.3 LTS, `protobuf-java` is provided:

Maven `pom.xml`:

```xml
<dependency>
  <groupId>com.google.protobuf</groupId>
  <artifactId>protobuf-java</artifactId>
  <version>3.25.5</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "com.google.protobuf" % "protobuf-java" % "3.25.5" % "provided"
```

For libraries not provided by Databricks Runtime, either package them in your JAR using [sbt-assembly](https://github.com/sbt/sbt-assembly) or [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/), or install them as [compute-scoped libraries](<../../18_Compute/libraries/_index.md>).

#### Dedicated access mode

The Databricks Runtime includes many common libraries beyond Spark. Find the complete list of provided libraries and versions in the **System Environment** section of the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for your Databricks Runtime version (for example, [Databricks Runtime 17.3 LTS](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/17.3lts#system-environment)).

For libraries provided by Databricks Runtime, add them as dependencies with scope `provided`. For example, in Databricks Runtime 17.3 LTS, `protobuf-java` is provided:

Maven `pom.xml`:

```xml
<dependency>
  <groupId>com.google.protobuf</groupId>
  <artifactId>protobuf-java</artifactId>
  <version>3.25.5</version>
  <scope>provided</scope>
</dependency>
```

sbt `build.sbt`:

```scala
libraryDependencies += "com.google.protobuf" % "protobuf-java" % "3.25.5" % "provided"
```

For libraries not provided by Databricks Runtime, either package them in your JAR using [sbt-assembly](https://github.com/sbt/sbt-assembly) or [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/), or install them as [compute-scoped libraries](<../../18_Compute/libraries/_index.md>).
