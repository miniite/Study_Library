---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/recover_python_functions/03_Troubleshoot_python_exited_with_co"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Python errors in Azure Functions - Troubleshoot: python exited with code 137

[← Troubleshoot: cannot import 'cygrpc'](<02_Troubleshoot_cannot_import_cygrpc.md>) · [Troubleshoot: python exited with code 139 →](<04_Troubleshoot_python_exited_with_co.md>) · section 3/8 of [Troubleshoot Python errors in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to troubleshoot Python functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions](https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Code 137 errors are typically caused by out-of-memory issues in your Python function app. As a result, you get the following Azure Functions error message:

>Microsoft.Azure.WebJobs.Script.Workers.WorkerProcessExitException : python exited with code 137

This error occurs when a Python function app is forced to terminate by the operating system with a `SIGKILL` signal. This signal usually indicates an out-of-memory error in your Python process. The Azure Functions platform has a [service limitation](<../../01_Overview_and_Resources/functions_scale/06_Service_limits.md#service-limits>) that terminates any function apps that exceed this limit.

To analyze the memory bottleneck in your function app, see [Profile Python function app in local development environment](<../python_memory_profiler_reference/_index.md>).

---
