---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_jars_in_workflows/02_Step_1_Build_a_JAR"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run JARs on serverless compute - Step 1: Build a JAR

[← Requirements](<01_Requirements.md>) · [Step 2: Create a job to run the JAR →](<03_Step_2_Create_a_job_to_run_the_JAR.md>) · section 2/4 of [Create and run JARs on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Package Java or Scala code in a JAR and run it as a JAR task on serverless compute in a Lakeflow Job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Scala

1. Run the following command to create a Scala project:

   ```bash
   sbt new scala/scala-seed.g8
   ```

   When prompted, enter a project name, for example, `my-spark-app`.
2. Next, delete the seed's stub files and create the directory for your source:

   ```bash
   cd my-spark-app
   rm src/main/scala/example/Hello.scala
   rm src/test/scala/example/HelloSpec.scala
   rm project/Dependencies.scala
   mkdir -p src/main/scala/com/examples
   ```
3. Replace the contents of your `build.sbt` file with the following:

   ```scala
   name := "my-spark-app"

   // Set the dependency versions
   scalaVersion := "2.13.16"
   javacOptions ++= Seq("--release", "17")
   scalacOptions ++= Seq("-release", "17")

   libraryDependencies += "com.databricks" %% "databricks-connect" % "17.3.2" % "provided"
   // Your other dependencies go here. Use %% for Scala libraries so sbt picks the _2.13 artifact.

   // Fork a new JVM on run so our javaOptions are applied.
   fork := true
   javaOptions += "--add-opens=java.base/java.nio=ALL-UNNAMED"
   ```
4. Edit or create a `project/plugins.sbt` file, and add this line:

   ```scala
   addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "2.3.1")
   ```
5. Create your main class in `src/main/scala/com/examples/SparkJar.scala`:

   ```scala
   package com.examples

   import org.apache.spark.sql.SparkSession

   object SparkJar {
     def main(args: Array[String]): Unit = {
       val spark = SparkSession.builder().getOrCreate()

       // Prints the arguments to the class, which
       // are job parameters when run as a job:
       println(args.mkString(", "))

       // Shows using spark:
       println(spark.version)
       println(spark.range(10).limit(3).collect().mkString(" "))
     }
   }
   ```
6. To build your JAR file, run the following command:

   ```bash
   sbt assembly
   ```

   The compiled JAR is created in the `target/` folder as `my-spark-app-assembly-0.1.0-SNAPSHOT.jar`.

### Java

1. Run the following commands to create a Maven project structure:

   ```bash
   mkdir -p my-spark-app/src/main/java/com/examples
   cd my-spark-app
   ```
2. Create a `pom.xml` file in the project root with the following contents:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <project xmlns="http://maven.apache.org/POM/4.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
            http://maven.apache.org/xsd/maven-4.0.0.xsd">
     <modelVersion>4.0.0</modelVersion>

     <groupId>com.examples</groupId>
     <artifactId>my-spark-app</artifactId>
     <version>1.0-SNAPSHOT</version>

     <properties>
       <maven.compiler.release>17</maven.compiler.release>
       <scala.binary.version>2.13</scala.binary.version>
       <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
     </properties>

     <dependencies>
       
       <dependency>
         <groupId>com.databricks</groupId>
         <artifactId>databricks-connect_${scala.binary.version}</artifactId>
         <version>17.3.2</version>
         <scope>provided</scope>
       </dependency>
     </dependencies>

     <build>
       <plugins>
         
         <plugin>
           <groupId>org.apache.maven.plugins</groupId>
           <artifactId>maven-shade-plugin</artifactId>
           <version>3.6.1</version>
           <executions>
             <execution>
               <phase>package</phase>
               <goals>
                 <goal>shade</goal>
               </goals>
               <configuration>
                 <transformers>
                   <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                     <mainClass>com.examples.SparkJar</mainClass>
                   </transformer>
                 </transformers>
               </configuration>
             </execution>
           </executions>
         </plugin>
       </plugins>
     </build>
   </project>
   ```
3. Create your main class in `src/main/java/com/examples/SparkJar.java`:

   ```java
   package com.examples;

   import org.apache.spark.sql.SparkSession;
   import java.util.stream.Collectors;

   public class SparkJar {
     public static void main(String[] args) {
       SparkSession spark = SparkSession.builder().getOrCreate();

       // Prints the arguments to the class, which
       // are job parameters when run as a job:
       System.out.println(String.join(", ", args));

       // Shows using spark:
       System.out.println(spark.version());
       System.out.println(
         spark.range(10).limit(3).collectAsList().stream()
           .map(Object::toString)
           .collect(Collectors.joining(" "))
       );
     }
   }
   ```
4. To build your JAR file, run the following command:

   ```bash
   mvn clean package
   ```

   The compiled JAR is created in the `target/` folder as `my-spark-app-1.0-SNAPSHOT.jar`.

### Manage dependencies

To make a library available to your JAR on serverless compute:

- **Use a [provided library](#provided-libraries)**: Serverless compute includes Databricks Connect and a curated set of common libraries. If your version is compatible, declare it `provided` in your build and don't include it in your JAR.
- **Attach as an environment library**: Add a library to your [serverless environment](<../../18_Compute/dependencies/_index.md>) if it isn't already provided. Use this for runtime-only libraries you don't want to include.
- **Connect to an external database**: For JDBC sources, use a [JDBC connection](<../../06_Data_guides/jdbc_connection/_index.md>) instead of including a driver. JDBC connections are Unity Catalog-managed. Credentials, lineage, and governance are handled for you.

#### Provided libraries

The following libraries are required dependencies and are available by default on serverless compute. Declare them `provided` in your build. Bundling your own versions of these libraries triggers a `NoSuchMethodError` at runtime.

Note

The library versions listed below are for **serverless environment version 4**. For installed libraries for other environment versions, see the [serverless environment version notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) reference.

- `com.databricks:databricks-connect_2.13`, version 17.3.2
- `org.scala-lang:scala-library_2.13`, version 2.13.16
- `org.scala-lang:scala-reflect_2.13`, version 2.13.16
- `org.slf4j:slf4j-api`, version 2.0.10
- `org.apache.logging.log4j:log4j-api`, version 2.20.0
- `org.apache.logging.log4j:log4j-core`, version 2.20.0
- `org.apache.httpcomponents:httpclient`, version 4.5.14
- `org.apache.httpcomponents:httpcore`, version 4.4.16
- `com.fasterxml.jackson.core:jackson-databind`, version 2.15.2
- `com.fasterxml.jackson.core:jackson-core`, version 2.15.2
- `com.fasterxml.jackson.core:jackson-annotations`, version 2.15.2
- `com.fasterxml.jackson.datatype:jackson-datatype-jsr310`, version 2.15.2
- `com.google.guava:guava`, version 32.0.1-jre
- `commons-io:commons-io`, version 2.14.0
- `org.json4s:json4s-jackson_2.13`, version 4.0.7
- `org.apache.commons:commons-lang3`, version 3.14.0
- `org.apache.commons:commons-configuration2`, version 2.11.0
- `org.apache.commons:commons-text`, version 1.12.0
- `com.databricks:databricks-sdk-java`, version 0.52.0
- `com.databricks:databricks-dbutils-scala_2.13`, version 0.1.4
