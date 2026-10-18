---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_java/02_Authenticate_the_Databricks_SDK_fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Java - Authenticate the Databricks SDK for Java with your Azure Databricks account or workspace

[← Requirements + Get started with the Databricks SDK for Java](<01_Requirements_Get_started_with_the.md>) · [Code examples →](<03_Code_examples.md>) · section 2/6 of [Databricks SDK for Java](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use the Databricks SDK for Java to automate Databricks operations using Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SDK for Java implements the *Databricks unified authentication* standard, a consolidated and consistent architectural and programmatic approach to authentication. This approach helps make setting up and automating authentication with Azure Databricks more centralized and predictable. It enables you to configure Databricks authentication once and then use that configuration across multiple Databricks tools and SDKs without further authentication configuration changes. For more information, including more complete code examples in Java, see [Databricks unified authentication](<../unified_auth.md>).

Note

The Databricks SDK for Java has not yet implemented [Authenticate with Azure managed identities](<../azure_mi/_index.md>).

Some of the available coding patterns to initialize Databricks authentication with the Databricks SDK for Java include:

- Use Databricks default authentication by doing one of the following:

  - Create or identify a custom [Databricks configuration profile](<../config_profiles.md>) with the required fields for the target Databricks authentication type. Then set the `DATABRICKS_CONFIG_PROFILE` environment variable to the name of the custom configuration profile.
  - Set the required environment variables for the target Databricks authentication type.

  Then instantiate for example a `WorkspaceClient` object with Databricks default authentication as follows:

  ```java
  import com.databricks.sdk.WorkspaceClient;
  // ...
  WorkspaceClient w = new WorkspaceClient();
  // ...
  ```
- Hard-coding the required fields is supported but not recommended, as it risks exposing sensitive information in your code, such as Azure Databricks personal access tokens. The following example hard-codes Azure Databricks host and access token values for Databricks token authentication:

  ```java
  import com.databricks.sdk.WorkspaceClient;
  import com.databricks.sdk.core.DatabricksConfig;
  // ...
  DatabricksConfig cfg = new DatabricksConfig()
    .setHost("https://...")
    .setToken("...");
  WorkspaceClient w = new WorkspaceClient(cfg);
  // ...
  ```

See also [Authentication](https://github.com/databricks/databricks-sdk-java#authentication) in the Databricks SDK for Java README.

### Use Databricks Utilities and Java with the Databricks SDK for Java

[Databricks Utilities](<../databricks_utils/_index.md>) provides several helper functions to make it easy to work with object storage efficiently, chain and parameterize notebooks, and work with secrets. Databricks provides a [Databricks Utilities for Scala](https://central.sonatype.com/artifact/com.databricks/databricks-dbutils-scala_2.12) library, which you can call with Java code, to enable you to programmatically access Databricks Utilities.

To use Java code to call the Databricks Utilities for Scala, do the following:

1. In your Java project, declare a dependency on the Databricks SDK for Java, as described in the previous section.
2. Declare a dependency on the Databricks Utilities for Scala library. To do this, add the following `<dependency>` to the `pom.xml` file's existing `<dependencies>` section:

   ```xml
   <dependency>
     <groupId>com.databricks</groupId>
     <artifactId>databricks-dbutils-scala_2.12</artifactId>
     <version>0.1.4</version>
   </dependency>
   ```

   Note

   Be sure to replace `0.1.4` with the latest version of the Databricks Utilities for Scala library. You can find the latest version in the [Maven central repository](https://central.sonatype.com/artifact/com.databricks/databricks-dbutils-scala_2.12/versions).
3. Instruct your project to take the declared dependency on the Databricks Utilities for Scala. For example, in IntelliJ IDEA, in your project's **Project** tool window, click your project's root node, and then click **Maven > Reload Project**.
4. Add code to import and then call the Databricks Utility for Scala. For example, the following code automates a Unity Catalog volume. This example creates a file named `zzz_hello.txt` in the volume's path within the workspace, reads the data from the file, and then deletes the file:

   ```java
   import com.databricks.sdk.core.DatabricksConfig;
   import com.databricks.sdk.scala.dbutils.DBUtils;

   public class Main {
     public static void main(String[] args) {
       String filePath = "/Volumes/main/default/my-volume/zzz_hello.txt";
       String fileData = "Hello, Databricks!";
       DBUtils dbutils = DBUtils.getDBUtils(new DatabricksConfig().setProfile("DEFAULT"));

       dbutils.fs().put(filePath, fileData, true);

       System.out.println(dbutils.fs().head(filePath, 18));

       dbutils.fs().rm(filePath, false);
     }
   }
   ```
5. Build your project and run your main file.
