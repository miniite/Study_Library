---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_java/04_Use_Scala_with_the_Databricks_SDK"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Java - Use Scala with the Databricks SDK for Java

[← Code examples](<03_Code_examples.md>) · [Testing →](<05_Testing.md>) · section 4/6 of [Databricks SDK for Java](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use the Databricks SDK for Java to automate Databricks operations using Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Scala projects with the Databricks SDK for Java. Your development machine must have:

- Azure Databricks [authentication](#authentication) configured.
- A Scala-compatible integrated development environment (IDE) is recommended. Databricks recommends [IntelliJ IDEA](https://www.jetbrains.com/idea) with the [Scala plugin](https://www.jetbrains.com/help/idea/discover-intellij-idea-for-scala.html). These instructions were tested with IntelliJ IDEA Community Edition 2023.3.6. If you use a different version or edition of IntelliJ IDEA, the following instructions might vary.
- A Java Development Kit (JDK) that is compatible with Java 8 or above. If you want to run your applications or use your libraries on an Azure Databricks cluster, Databricks recommends that you use a version of JDK that matches the JDK version on the cluster. To find the JDK version that is included with a specific Databricks Runtime, see [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). If you use IntelliJ IDEA, you can choose an existing local JDK installation or install a new JDK locally during Scala project creation.
- A Scala build tool. Databricks recommends `sbt`. If you use IntelliJ IDEA, you can choose the `sbt` version to use during Scala project creation.
- Scala. If you want to run your applications or use your libraries on an Azure Databricks cluster, Databricks recommends that you use a version of Scala that matches the Scala version on the cluster. To find the Scala version that is included with a specific Databricks Runtime, see [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). If you use IntelliJ IDEA, you can choose the Scala version to use during Scala project creation.

To configure, build, and run your Scala project:

1. In your project's `build.sbt` file, take a dependency on the Databricks SDK for Java library by adding the following line to the end of the file, and then save the file:

   ```
   libraryDependencies += "com.databricks" % "databricks-sdk-java" % "0.2.0"
   ```

   Note

   Be sure to replace `0.2.0` with the latest version of the Databricks SDK for Java library. You can find the latest version in the [Maven central repository](https://central.sonatype.com/artifact/com.databricks/databricks-sdk-java/versions).
2. Instruct your project to take the declared dependency on the Databricks SDK for Java. For example, in IntelliJ IDEA, click the **Load sbt changes** notification icon.
3. Add code to import the Databricks SDK for Java and to list all of the clusters in your Azure Databricks workspace. For example, in a project's `Main.scala` file, the code might be as follows:

   ```scala
   import com.databricks.sdk.WorkspaceClient
   import com.databricks.sdk.service.compute.ListClustersRequest

   object Main {
     def main(args: Array[String]): Unit = {
       val w = new WorkspaceClient()

       w.clusters().list(new ListClustersRequest()).forEach{
         elem => println(elem.getClusterName)
       }
     }
   }
   ```

   Note

   By not setting any arguments in the preceding call to `val w = new WorkspaceClient()`, the Databricks SDK for Java uses its default process for trying to perform Azure Databricks authentication. To override this default behavior, see the following [authentication](#authentication) section.
4. Build your project. For example, to do this in IntelliJ IDEA, from the main menu, click **Build > Build Project**.
5. Run your main file. For example, to do this in IntelliJ IDEA for a project's `Main.scala` file, from the main menu, click **Run > Run 'Main.scala'**.
6. The list of clusters appears. For example, in IntelliJ IDEA, this is in the **Run** tool window. To display this tool window, from the main menu, click **View > Tool Windows > Run**.

### Use Databricks Utilities and Scala with the Databricks SDK for Java

[Databricks Utilities](<../databricks_utils/_index.md>) provides several helper functions to make it easy to work with object storage efficiently, chain and parameterize notebooks, and work with secrets. Databricks provides a [Databricks Utilities for Scala](https://central.sonatype.com/artifact/com.databricks/databricks-dbutils-scala_2.12) library to enable you to programmatically access Databricks Utilities with Scala.

To call the Databricks Utilities for Scala, do the following:

1. In your Scala project, declare a dependency on the Databricks SDK for Java, as described in the previous section.
2. Declare a dependency on the Databricks Utilities for Scala library. For example, in your project's `build.sbt` file, add the following line to the end of the file, and then save the file:

   ```
   libraryDependencies += "com.databricks" % "databricks-dbutils-scala_2.12" % "0.1.4"
   ```

   Note

   Be sure to replace `0.1.4` with the latest version of the Databricks Utilities for Scala library. You can find the latest version in the [Maven central repository](https://central.sonatype.com/artifact/com.databricks/databricks-dbutils-scala_2.12/versions).
3. Instruct your project to take the declared dependency on the Databricks Utilities for Scala. For example, in IntelliJ IDEA, click the **Load sbt changes** notification icon.
4. Add code to import and then call the Databricks Utility for Scala. For example, the following code automates a Unity Catalog volume. This example creates a file named `zzz_hello.txt` in the volume's path within the workspace, reads the data from the file, and then deletes the file:

   ```scala
   import com.databricks.sdk.scala.dbutils.DBUtils

   object Main {
     def main(args: Array[String]): Unit = {
       val filePath = "/Volumes/main/default/my-volume/zzz_hello.txt"
       val fileData = "Hello, Databricks!"
       val dbutils = DBUtils.getDBUtils()

       dbutils.fs.put(
         file = filePath,
         contents = fileData,
         overwrite = true
       )

       println(dbutils.fs.head(filePath))

       dbutils.fs.rm(filePath)
     }
   }
   ```

   Note

   By not setting any arguments in the preceding call to `val dbutils = DBUtils.getDBUtils()`, Databricks Utilities for Scala uses its default process for trying to perform Azure Databricks authentication.

   To override this default behavior, pass an instantiated `DatabricksCfg` object as an argument to `getDBUtils`. For more information, see the preceding [authentication](#authentication) section.

   Note, however, that if your code is running inside of the Databricks Runtime, this `DatabricksCfg` object is ignored. This is because the Databricks Utilities for Scala delegates to the built-in Databricks Utilities when running inside of the Databricks Runtime.
5. Build your project and run your main file.

To access Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>), use `files` within `WorkspaceClient`. See [Manage files in Unity Catalog volumes](#files-in-volumes). You cannot use `DBUtils.getDBUtils()` to access volumes.
