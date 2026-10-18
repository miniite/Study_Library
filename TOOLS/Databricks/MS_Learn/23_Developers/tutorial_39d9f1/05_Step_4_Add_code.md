---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_39d9f1/05_Step_4_Add_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run code from IntelliJ IDEA on classic compute - Step 4: Add code

[← Step 3: Add the Databricks Connect package](<04_Step_3_Add_the_Databricks_Connect.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Run code from IntelliJ IDEA on classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to run code on classic compute using Databricks Connect for Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your **Project** tool window, open the file named `Main.scala`, in ***project-name* > src > main > scala**.
2. Replace any existing code in the file with the following code and then save the file, depending on the name of your configuration profile.

   If your configuration profile from Step 1 is named `DEFAULT`, replace any existing code in the file with the following code, and then save the file:

   ```scala
   package org.example.application

   import com.databricks.connect.DatabricksSession
   import org.apache.spark.sql.SparkSession

   object Main {
     def main(args: Array[String]): Unit = {
       val spark = DatabricksSession.builder().remote().getOrCreate()
       val df = spark.read.table("samples.nyctaxi.trips")
       df.limit(5).show()
     }
   }
   ```

   If your configuration profile from Step 1 is not named `DEFAULT`, replace any existing code in the file with the following code instead. Replace the placeholder `<profile-name>` with the name of your configuration profile from Step 1, and then save the file:

   ```scala
   package org.example.application

   import com.databricks.connect.DatabricksSession
   import com.databricks.sdk.core.DatabricksConfig
   import org.apache.spark.sql.SparkSession

   object Main {
     def main(args: Array[String]): Unit = {
       val config = new DatabricksConfig().setProfile("<profile-name>")
       val spark = DatabricksSession.builder().sdkConfig(config).getOrCreate()
       val df = spark.read.table("samples.nyctaxi.trips")
       df.limit(5).show()
     }
   }
   ```

## Step 5: Configure the VM options

1. Import the current directory in your IntelliJ where `build.sbt` is located.
2. Choose Java 17 in IntelliJ. Go to **File** > **Project Structure** > **SDKs**.
3. Open `src/main/scala/com/examples/Main.scala`.
4. Navigate to the configuration for Main to add VM options:

   ![Edit Main](<../../_media/intellij_edit_main_8b3ccd_20cb42.png>)

   ![Add VM options](<../../_media/intellij_add_vm_options_5f5963_8ecd09.png>)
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

## Step 6: Run the code

1. Start the target cluster in your remote Azure Databricks workspace.
2. After the cluster has started, on the main menu, click **Run > Run 'Main'**.
3. In the **Run** tool window (**View > Tool Windows > Run**), on the **Main** tab, the first 5 rows of the `samples.nyctaxi.trips` table appear.

## Step 7: Debug the code

1. With the target cluster still running, in the preceding code, click the gutter next to `df.limit(5).show()` to set a breakpoint.
2. On the main menu, click **Run > Debug 'Main'**. In the **Debug** tool window (**View > Tool Windows > Debug**), on the **Console** tab, click the calculator (**Evaluate Expression**) icon.
3. Enter the expression `df.schema`.
4. Click **Evaluate** to show the DataFrame's schema.
5. In the **Debug** tool window's sidebar, click the green arrow (**Resume Program**) icon. The first 5 rows of the `samples.nyctaxi.trips` table appear in the **Console** pane.

   ![Debug the IntelliJ IDEA project](<../../_media/debug_project_intellij_idea_9ede3f_b8afbc.png>)
