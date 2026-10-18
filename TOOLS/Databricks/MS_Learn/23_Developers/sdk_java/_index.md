---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_java"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Java

**Learn page, split into 6 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks SDK for Java to automate Databricks operations using Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-java); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends Declarative Automation Bundles for creating, developing, deploying, and testing jobs and other Databricks resources as source code. See [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

In this article, you learn how to automate Azure Databricks operations and accelerate development with the [Databricks SDK for Java](https://github.com/databricks/databricks-sdk-java). This article supplements the Databricks SDK for Java [README](https://github.com/databricks/databricks-sdk-java/blob/main/README.md), [API reference](https://javadoc.io/doc/com.databricks/databricks-sdk-java), and [examples](https://github.com/databricks/databricks-sdk-java/tree/main/examples).

Note

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and is okay to use in production.

During the Beta period, Databricks recommends that you pin a dependency on the specific minor version of the Databricks SDK for Java that your code depends on. For example, you can pin dependencies in files such as `pom.xml` for Maven. For more information about pinning dependencies, see [Introduction to the Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html).

## Sections (read in order)

1. [Requirements + Get started with the Databricks SDK for Java](<01_Requirements_Get_started_with_the.md>)
2. [Authenticate the Databricks SDK for Java with your Azure Databricks account or workspace](<02_Authenticate_the_Databricks_SDK_fo.md>)
3. [Code examples](<03_Code_examples.md>)
4. [Use Scala with the Databricks SDK for Java](<04_Use_Scala_with_the_Databricks_SDK.md>)
5. [Testing](<05_Testing.md>)
6. [Troubleshooting](<06_Troubleshooting.md>)
