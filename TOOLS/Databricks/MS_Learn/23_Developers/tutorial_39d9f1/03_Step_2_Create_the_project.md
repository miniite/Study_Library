---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_39d9f1/03_Step_2_Create_the_project"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run code from IntelliJ IDEA on classic compute - Step 2: Create the project

[← Step 1: Configure Azure Databricks authentication](<02_Step_1_Configure_Azure_Databricks.md>) · [Step 3: Add the Databricks Connect package →](<04_Step_3_Add_the_Databricks_Connect.md>) · section 3/5 of [Tutorial: Run code from IntelliJ IDEA on classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to run code on classic compute using Databricks Connect for Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Start IntelliJ IDEA.
2. On the main menu, click **File > New > Project**.
3. Give your project some meaningful **Name**.
4. For **Location**, click the folder icon, and complete the on-screen directions to specify the path to your new Scala project.
5. For **Language**, click **Scala**.
6. For **Build system**, click **sbt**.
7. In the **JDK** drop-down list, select an existing installation of the JDK on your development machine that matches the JDK version on your cluster, or select **Download JDK** and follow the on-screen instructions to download a JDK that matches the JDK version on your cluster. See [Requirements](<../install_be563c.md#requirements>).

   Note

   Choosing a JDK install that is above or below the JDK version on your cluster might produce unexpected results, or your code might not run at all.
8. In the **sbt** drop-down list, select the latest version.
9. In the **Scala** drop-down list, select the version of Scala that matches the Scala version on your cluster. See [Requirements](<../install_be563c.md#requirements>).

   Note

   Choosing a Scala version that is below or above the Scala version on your cluster might produce unexpected results, or your code might not run at all.
10. Make sure the **Download sources** box next to **Scala** is checked.
11. For **Package prefix**, enter some package prefix value for your project's sources, for example `org.example.application`.
12. Make sure the **Add sample code** box is checked.
13. Click **Create**.

![Create the IntelliJ IDEA project](<../../_media/create_project_intellij_idea_d79a59_fa9cea.png>)
