---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_local/02_Local_runtime_and_tools"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code and test Azure Functions locally - Local runtime and tools

[← Local development environments](<01_Local_development_environments.md>) · [Local project files →](<03_Local_project_files.md>) · section 2/7 of [Code and test Azure Functions locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to code and test Azure Functions on your local computer before you run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> The Azure Functions CLI (v5) is currently in preview. This preview version doesn't yet support Java and PowerShell. To work with currently unsupported languages, continue to use [Azure Functions Core Tools v4](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-core-tools-reference).

There are two command-line tools that ship as `func.exe` for Azure Functions:

| | [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local) | [Azure Functions CLI](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-cli-develop-local) |
| --- | --- | --- |
| **func.exe version** | v4 | v5 |
| **Support level** | General availability (GA) | Preview |
| **Install footprint** | Full binary that includes all commands and capabilities for all native languages. | Small base install, plus workloads per-language and other features you add as needed. The host ships as its own workload, so you get the latest host version without re-downloading the CLI. |
| **Use when...** | You need full GA support for all development workflows. | You want a lightweight, workload-based experience with new features like quickstart templates and profiles that keep your local environment in sync with your Azure hosting plan configuration. |
