---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_jar"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/scala-jar"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a Scala JAR using Declarative Automation Bundles

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/scala-jar)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to build and deploy a Scala JAR to serverless compute using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/scala-jar](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/scala-jar); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to build, deploy, and run a Scala JAR with Declarative Automation Bundles. For information about bundles, see [What are Declarative Automation Bundles?](<bundles_ac2b9f.md>).

For example configuration that builds a Java JAR and uploads it to Unity Catalog, see [Bundle that uploads a JAR file to Unity Catalog](<examples_aa3d9c/_index.md>).

## Requirements

This tutorial requires that your Databricks workspace meets the following requirements:

- Unity Catalog is enabled. See [Enable a workspace for Unity Catalog](<../27_Unity_Catalog/enable_workspaces.md>).
- You must have a Unity Catalog volume in Databricks where you want to store the build artifacts, and permissions to upload the JAR to a specified volume path. See [Create and manage Unity Catalog volumes](<../06_Data_guides/utility_commands.md>).
- [Serverless compute](<../18_Compute/serverless.md>) is enabled. Make sure to review the serverless compute [feature limitations](<../18_Compute/limitations/_index.md>).
- Your workspace is in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-availability).

In addition, your local development environment must have the following installed:

- Java Development Kit (JDK) 17
- [IntelliJ IDEA](https://www.jetbrains.com/help/idea/installation-guide.html)
- [sbt](https://www.scala-sbt.org/download/)
- Databricks CLI version 0.218.0 or above. To check your installed version of the Databricks CLI, run the command `databricks -v`. To install the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- Databricks CLI authentication is configured with a `DEFAULT` profile. To configure authentication, see [Configure access to your workspace](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/tutorial#auth).

## Step 1: Create the bundle

First, create the bundle using the [bundle init command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#init) and the Scala project bundle template.

The Scala JAR bundle template creates a bundle that builds a JAR, uploads it to the specified volume, and defines a job with a Spark task with the JAR that runs on serverless compute. The Scala in the template project defines a UDF that applies a simple transformation to a sample DataFrame and outputs the results. The source for the template is in the [bundle-examples repository](https://github.com/databricks/bundle-examples/tree/main/contrib/templates/default-scala).

1. Run the following command in a terminal window on your local development machine. It prompts for the value of some required fields.

   ```bash
   databricks bundle init default-scala
   ```
2. For a name for the project, enter `my_scala_project`. This determines the name of the root directory for this bundle. This root directory is created within your current working directory.
3. For volumes destination path, provide the Unity Catalog volumes path in Databricks where you want the bundle directory to be created that will contain the JAR and other artifacts, for example `/Volumes/my-catalog/my-schema/bundle-volumes`.

   Note

   The template project configures serverless compute, but if you change it to use classic compute, your admin may need to allowlist the Volumes JAR path you specify. See [Allowlist libraries and init scripts on compute with standard access mode (formerly shared access mode)](<../18_Compute/allowlist.md>).

## Step 2: Configure VM options

1. Import the current directory in your IntelliJ where `build.sbt` is located.
2. Choose Java 17 in IntelliJ. Go to **File** > **Project Structure** > **SDKs**.
3. Open `src/main/scala/com/examples/Main.scala`.
4. Navigate to the configuration for Main to add VM options:

   ![Edit Main](<../_media/intellij_edit_main_8b3ccd_20cb42.png>)

   ![Add VM options](<../_media/intellij_add_vm_options_5f5963_8ecd09.png>)
5. Add the following to your VM options:

   ```
   --add-opens=java.base/java.nio=ALL-UNNAMED
   ```

Tip

Alternatively, or if you are using Visual Studio Code, add the following to your sbt build file:

```
fork := true
javaOptions += "--add-opens=java.base/java.nio=ALL-UNNAMED"
```

Then run your application from the terminal:

```
sbt run
```

## Step 3: Explore the bundle

To view the files that the template generated, switch to the root directory of your newly created bundle and open this directory in your IDE. The template uses sbt to compile and package Scala files and works with Databricks Connect for local development. For detailed information, see the generated project README.md.

Files of particular interest include the following:

- `databricks.yml`: This file specifies the bundle's programmatic name, includes a reference to the job definition, and specifies settings about the target workspace.
- `resources/my_scala_project.job.yml`: This file specifies the job's JAR task and cluster settings.
- `src/`: This directory includes the source files for the Scala project.
- `build.sbt`: This file contains important build and dependent library settings.
- `README.md`: This file contains these getting started steps, and local build instructions and settings.

## Step 4: Validate the project's bundle configuration file

Next, check whether the bundle configuration is valid using the [bundle validate command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#validate).

1. From the root directory, run the Databricks CLI `bundle validate` command. Among other checks, this verifies that the volume specified in the configuration file exists in the workspace.

   ```bash
   databricks bundle validate
   ```
2. If a summary of the bundle configuration is returned, then the validation succeeded. If any errors are returned, fix the errors, then repeat this step.

If you make any changes to your bundle after this step, repeat this step to check whether your bundle configuration is still valid.

## Step 5: Deploy the local project to the remote workspace

Now deploy the bundle to your remote Azure Databricks workspace using the [bundle deploy command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#deploy). This step builds the JAR file and uploads it to the specified volume.

1. Run the Databricks CLI `bundle deploy` command:

   ```bash
   databricks bundle deploy -t dev
   ```
2. To check whether the locally built JAR file was deployed:

   1. In your Azure Databricks workspace's sidebar, click **Catalog Explorer**.
   2. Navigate to the volume destination path you specified when you initialized the bundle. The JAR file should be located in the following folder inside that path: `/my_scala_project/dev/<user-name>/.internal/`.
3. To check whether the job was created:

   1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
   2. Optionally, select the **Jobs** and **Owned by me** filters.
   3. Click **[dev `<your-username>`] `my_scala_project`**.
   4. Click the **Tasks** tab.

   There should be one task: **main\_task**.

If you make any changes to your bundle after this step, repeat the validation and deployment steps.

## Step 6: Run the deployed project

Finally, run the Azure Databricks job using the [bundle run command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#run).

1. From the root directory, run the Databricks CLI `bundle run` command, specifying the name of the job in the definition file `my_scala_project.job.yml`:

   ```bash
   databricks bundle run -t dev my_scala_project
   ```
2. Copy the value of `Run URL` that appears in your terminal and paste this value into your web browser to open your Azure Databricks workspace.
3. In your Azure Databricks workspace, after the task completes successfully and shows a green title bar, click the **main\_task** task to see the results.
