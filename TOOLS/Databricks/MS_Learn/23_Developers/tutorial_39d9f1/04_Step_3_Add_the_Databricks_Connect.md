---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_39d9f1/04_Step_3_Add_the_Databricks_Connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run code from IntelliJ IDEA on classic compute - Step 3: Add the Databricks Connect package

[← Step 2: Create the project](<03_Step_2_Create_the_project.md>) · [Step 4: Add code →](<05_Step_4_Add_code.md>) · section 4/5 of [Tutorial: Run code from IntelliJ IDEA on classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to run code on classic compute using Databricks Connect for Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. With your new Scala project open, in your **Project** tool window (**View > Tool Windows > Project**), open the file named `build.sbt`, in ***project-name* > target**.
2. Add the following code to the end of the `build.sbt` file, which declares your project's dependency on a specific version of the Databricks Connect library for Scala, compatible with the Databricks Runtime version of your cluster:

   ```
   libraryDependencies += "com.databricks" %% "databricks-connect" % "17.3.+"
   ```

   Replace `17.3` with the version of the Databricks Connect library that matches the Databricks Runtime version on your cluster. For example, Databricks Connect 17.3.+ matches Databricks Runtime 17.3 LTS. You can find the Databricks Connect library version numbers in the [Maven central repository (for Databricks Runtime 16.4 LTS and below)](https://central.sonatype.com/artifact/com.databricks/databricks-connect/versions) or the [Maven central repository (for Databricks Runtime 17.0 and above)](https://central.sonatype.com/artifact/com.databricks/databricks-connect_2.13/versions).

   Note

   When building with Databricks Connect, do not include Apache Spark artifacts such as `org.apache.spark:spark-core` in your project. Instead, compile directly against Databricks Connect.
3. Click the **Load sbt changes** notification icon to update your Scala project with the new library location and dependency.

   ![Install the Databricks Connect package](<../../_media/install_package_intellij_idea_bd17ce_74c596.png>)
4. Wait until the `sbt` progress indicator at the bottom of the IDE disappears. The `sbt` load process might take a few minutes to complete.
