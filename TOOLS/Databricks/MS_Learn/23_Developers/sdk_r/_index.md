---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for R

**Learn page, split into 4 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks SDK for R to automate Databricks operations using R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers the Databricks SDK for R by Databricks Labs, which is in an [Experimental](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) state. To provide feedback, ask questions, and report issues, use the [Issues](https://github.com/databrickslabs/databricks-sdk-r/issues) tab in the Databricks SDK for R repository in GitHub.

In this article, you learn how to automate Azure Databricks operations in Azure Databricks workspaces with the [Databricks SDK for R](https://github.com/databrickslabs/databricks-sdk-r). This article supplements the [Databricks SDK for R documentation](https://databrickslabs.github.io/databricks-sdk-r/).

Note

The Databricks SDK for R does not support the automation of operations in Azure Databricks accounts. To call [account-level operations](https://docs.databricks.com/api/account), use a different Databricks SDK, for example:

- The [Databricks SDK for Python](<../sdk_python/_index.md>)
- The [Databricks SDK for Java](<../sdk_java/_index.md>)
- The [Databricks SDK for Go](<../sdk_go/_index.md>)

## Sections (read in order)

1. [Requirements + Get started with the Databricks SDK for R](<01_Requirements_Get_started_with_the.md>)
2. [Code examples](<02_Code_examples.md>)
3. [Logging](<03_Logging.md>)
4. [Testing](<04_Testing.md>)
