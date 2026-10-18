---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_39d9f1/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run code from IntelliJ IDEA on classic compute - Requirements

[← overview](<_index.md>) · [Step 1: Configure Azure Databricks authentication →](<02_Step_1_Configure_Azure_Databricks.md>) · section 1/5 of [Tutorial: Run code from IntelliJ IDEA on classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to run code on classic compute using Databricks Connect for Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must meet the following requirements:

- Your workspace, local environment, and compute meet the requirements for Databricks Connect for Scala. See [Databricks Connect usage requirements](<../requirements.md>).
- You must have your cluster ID available. To get your cluster ID, in your workspace, click **Compute** on the sidebar, and then click your cluster's name. In your web browser's address bar, copy the string of characters between `clusters` and `configuration` in the URL.
- You have the Java Development Kit (JDK) installed on your development machine. For information about the version to install, see [version support matrix](<../requirements.md#versions>).

  Note

  If you do not have a JDK installed, or if you have multiple JDK installs on your development machine, you can install or choose a specific JDK later in Step 1. Choosing a JDK install that is below or above the JDK version on your cluster might produce unexpected results, or your code might not run at all.
- You have [IntelliJ IDEA](https://www.jetbrains.com/help/idea/installation-guide.html) installed. This tutorial was tested with IntelliJ IDEA Community Edition 2023.3.6. If you use a different version or edition of IntelliJ IDEA, the following instructions might vary.
- You have the [Scala plugin](https://www.jetbrains.com/help/idea/discover-intellij-idea-for-scala.html) for IntelliJ IDEA installed.
