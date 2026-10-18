---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference

**Learn page, split into 24 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides reference documentation for the local runtime and tools that support Azure Functions. Use these tools to develop, manage, and run Azure Functions projects from your local computer. The binary name is `func` (or `func.exe` on Windows).

Two local development experiences ship as `func.exe`: Azure Functions Core Tools (GA) and the Azure Functions CLI (preview). Use the selector to choose which experience to view.

> **Important**
> The Azure Functions CLI (v5) is currently in preview. This preview version doesn't yet support Java and PowerShell. To work with currently unsupported languages, continue to use [Azure Functions Core Tools v4](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-core-tools-reference).

There are two command-line tools that ship as `func.exe` for Azure Functions:

| | [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local) | [Azure Functions CLI](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-cli-develop-local) |
| --- | --- | --- |
| **func.exe version** | v4 | v5 |
| **Support level** | General availability (GA) | Preview |
| **Install footprint** | Full binary that includes all commands and capabilities for all native languages. | Small base install, plus workloads per-language and other features you add as needed. The host ships as its own workload, so you get the latest host version without re-downloading the CLI. |
| **Use when...** | You need full GA support for all development workflows. | You want a lightweight, workload-based experience with new features like quickstart templates and profiles that keep your local environment in sync with your Azure hosting plan configuration. |

To learn more about using Core Tools, see [Work with Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>).

Core Tools commands are organized into the following contexts, each providing a unique set of actions.

| Command context | Description |
| ----- | ----- |
| [`func`](#func-init) | Commands to create and run functions on your local computer. |
| [`func azure`](#func-azure-functionapp-fetch-app-settings) | Commands to work with Azure resources, including publishing. |
| [`func azurecontainerapps`](#func-azurecontainerapps-deploy) | Commands to deploy a containerized function app to Azure Container Apps. |
| [`func bundles`](#func-bundles-add) | Commands to manage extension bundles. |
| [`func durable`](#func-durable-delete-task-hub)    | Commands to work with [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task). |
| [`func extensions`](#func-extensions-install) | Commands to install and manage extensions. |
| [`func kubernetes`](#func-kubernetes-deploy) | Commands to work with Kubernetes and Azure Functions. |
| [`func settings`](#func-settings-decrypt)   | Commands to manage environment settings for the local Functions host. |
| [`func templates`](#func-templates-list)  | Commands to list available function templates. |

Before using the commands in this article, [install the Core Tools](<../../04_Languages_and_Development/functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>). 

> **Important**
> The Azure Functions CLI (v5) is currently in preview. This preview version doesn't yet support Java and PowerShell. To work with currently unsupported languages, continue to use [Azure Functions Core Tools v4](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-core-tools-reference).

To learn more about using the CLI, including installation and workloads, see [Develop Azure Functions locally using the Azure Functions CLI](<../../04_Languages_and_Development/functions_cli_develop_local.md>).

The following built-in commands ship with the base CLI install:

| Command | Description |
| ----- | ----- |
| [`func init`](#func-init) | Initialize a new Azure Functions project. |
| [`func new`](#func-new) | Create a new function from a template. |
| [`func run`](#func-run) | Launch the Azure Functions host runtime locally. `func start` is a backward-compatible alias. |
| [`func quickstart`](#func-quickstart) | Browse and scaffold complete function apps from the quickstart template catalog. |
| [`func profile`](#func-profile) | Inspect and manage Azure Functions CLI profiles. |
| [`func setup`](#func-setup) | Prepare local Azure Functions CLI dependencies (host runtime, language workers, extension bundles). |
| [`func workload`](#func-workload) | Manage installed CLI workloads. |

Workloads might contribute additional top-level commands. Those commands appear only after you install the contributing workload.

## Sections (read in order)

1. [`func init`](<01_func_init.md>)
2. [`func new`](<02_func_new.md>)
3. [`func pack`](<03_func_pack.md>)
4. [`func run` (v1 only)](<04_func_run_v1_only.md>)
5. [`func start`](<05_func_start.md>)
6. [`func run`](<06_func_run.md>)
7. [`func quickstart`](<07_func_quickstart.md>)
8. [`func setup`](<08_func_setup.md>)
9. [`func workload install`](<09_func_workload_install.md>)
10. [`func workload update`](<10_func_workload_update.md>)
11. [`func azure functionapp`](<11_func_azure_functionapp.md>)
12. [`func azure functionapp logstream`](<12_func_azure_functionapp_logstream.md>)
13. [`func azure functionapp publish`](<13_func_azure_functionapp_publish.md>)
14. [`func azurecontainerapps deploy`](<14_func_azurecontainerapps_deploy.md>)
15. [`func durable get-instances`](<15_func_durable_get_instances.md>)
16. [`func durable get-runtime-status`](<16_func_durable_get_runtime_status.md>)
17. [`func durable purge-history`](<17_func_durable_purge_history.md>)
18. [`func durable raise-event`](<18_func_durable_raise_event.md>)
19. [`func durable start-new`](<19_func_durable_start_new.md>)
20. [`func extensions install`](<20_func_extensions_install.md>)
21. [`func kubernetes deploy`](<21_func_kubernetes_deploy.md>)
22. [`func settings list`](<22_func_settings_list.md>)
23. [Global options](<23_Global_options.md>)
24. [Available workloads](<24_Available_workloads.md>)
