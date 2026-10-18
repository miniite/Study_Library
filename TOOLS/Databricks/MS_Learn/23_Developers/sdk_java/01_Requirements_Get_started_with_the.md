---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_java/01_Requirements_Get_started_with_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Java - Requirements + Get started with the Databricks SDK for Java

[← overview](<_index.md>) · [Authenticate the Databricks SDK for Java with your Azure Databricks account or workspace →](<02_Authenticate_the_Databricks_SDK_fo.md>) · section 1/6 of [Databricks SDK for Java](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use the Databricks SDK for Java to automate Databricks operations using Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use the Databricks SDK for Java, your development machine must have:

- Azure Databricks [authentication](#authentication) configured.
- A Java Development Kit (JDK) that is compatible with Java 8 or above. Continuous integration (CI) testing with the Databricks SDK for Java is compatible with Java versions 8, 11, 17, and 20.
- A Java-compatible integrated development environment (IDE) is recommended. Databricks recommends [IntelliJ IDEA](https://www.jetbrains.com/idea).

1. In your project's `pom.xml` file, instruct your build system to take a dependency on the Databricks SDK for Java. To do this, add the following `<dependency>` to the `pom.xml` file's existing `<dependencies>` section. If the `<dependencies>` section does not already exist within the `pom.xml` file, you must also add the `<dependencies>` parent element to the `pom.xml` file.

   For example, to open your project's `pom.xml` file in IntelliJ IDEA, click **View > Tool Windows > Project**, and then double-click to open ***your-project-name* > src > pom.xml**.

   ```xml
   <dependencies>
     <dependency>
       <groupId>com.databricks</groupId>
       <artifactId>databricks-sdk-java</artifactId>
       <version>0.0.1</version>
     </dependency>
   </dependencies>
   ```

   Note

   Be sure to replace `0.0.1` with the latest version of the Databricks SDK for Java. You can find the latest version in the [Maven central repository](https://central.sonatype.com/artifact/com.databricks/databricks-sdk-java/versions).
2. Instruct your project to take the declared dependency on the Databricks SDK for Java. For example, in IntelliJ IDEA, in your project's **Project** tool window, right-click your project's root node, and then click **Reload Project**.
3. Add code to import the Databricks SDK for Java and to list all of the clusters in your Azure Databricks workspace. For example, in a project's `Main.java` file, the code might be as follows:

   ```java
   import com.databricks.sdk.WorkspaceClient;
   import com.databricks.sdk.service.compute.ClusterInfo;
   import com.databricks.sdk.service.compute.ListClustersRequest;

   public class Main {
     public static void main(String[] args) {
       WorkspaceClient w = new WorkspaceClient();

       for (ClusterInfo c : w.clusters().list(new ListClustersRequest())) {
         System.out.println(c.getClusterName());
       }
     }
   }
   ```

   Note

   By not setting any arguments in the preceding call to `WorkspaceClient w = new WorkspaceClient()`, the Databricks SDK for Java uses its default process for trying to perform Azure Databricks authentication. To override this default behavior, see the following [authentication](#authentication) section.
4. Build your project. For example, to do this in IntelliJ IDEA, from the main menu, click **Build > Build Project**.
5. Run your main file. For example, to do this in IntelliJ IDEA for a project's `Main.java` file, from the main menu, click **Run > Run 'Main'**.
6. The list of clusters appears. For example, in IntelliJ IDEA, this is in the **Run** tool window. To display this tool window, from the main menu, click **View > Tool Windows > Run**.
