---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/python_memory_profiler_reference"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/python-memory-profiler-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Profile Python apps memory usage in Azure Functions

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/python-memory-profiler-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to profile the memory usage of Python apps and identify memory bottleneck.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/python-memory-profiler-reference](https://learn.microsoft.com/en-us/azure/azure-functions/python-memory-profiler-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During development or after deploying your local Python function app project to Azure, it's a good practice to analyze for potential memory bottlenecks in your functions. Such bottlenecks can decrease the performance of your functions and lead to errors. The following instructions show you how to use the [memory-profiler](https://pypi.org/project/memory-profiler) Python package, which provides line-by-line memory consumption analysis of your functions as they execute.

> **Note**
> Memory profiling is intended only for memory footprint analysis in development environments. Please do not apply the memory profiler on production function apps.

## Sections (read in order)

1. [Prerequisites + Memory profiling process](<01_Prerequisites_Memory_profiling_pro.md>)
2. [Example](<02_Example.md>)
