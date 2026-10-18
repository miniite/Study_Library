---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/python_memory_profiler_reference/01_Prerequisites_Memory_profiling_pro"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/python-memory-profiler-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Profile Python apps memory usage in Azure Functions - Prerequisites + Memory profiling process

[← overview](<_index.md>) · [Example →](<02_Example.md>) · section 1/2 of [Profile Python apps memory usage in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to profile the memory usage of Python apps and identify memory bottleneck.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/python-memory-profiler-reference](https://learn.microsoft.com/en-us/azure/azure-functions/python-memory-profiler-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Before you start developing a Python function app, you must meet these requirements:

* [Python 3.10 or above](https://www.python.org/downloads). To check the full list of supported Python versions in Azure Functions, see the [Python developer guide](<../functions_reference_python/13_Running_and_deploying.md#supported-python-versions>).

* The [Azure Functions Core Tools](<../functions_run_local/_index.md>), version 4.x or greater. Check your version with `func --version`. To learn about updating, see [Azure Functions Core Tools on GitHub](https://github.com/Azure/azure-functions-core-tools).

* [Visual Studio Code](https://code.visualstudio.com/) installed on one of the [supported platforms](https://code.visualstudio.com/docs/supporting/requirements#_platforms).

* An active Azure subscription.

1. In your requirements.txt, add `memory-profiler` to ensure the package is bundled with your deployment. If you're developing on your local machine, you may want to [activate a Python virtual environment](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>) and do a package resolution by `pip install -r requirements.txt`.

2. In your function script (for example, *\_\_init\_\_.py* for the Python v1 programming model and *function_app.py* for the v2 model), add the following lines above the `main()` function. These lines ensure the root logger reports the child logger names, so that the memory profiling logs are distinguishable by the prefix `memory_profiler_logs`.

    ```python
    import logging
    import memory_profiler
    root_logger = logging.getLogger()
    root_logger.handlers[0].setFormatter(logging.Formatter("%(name)s: %(message)s"))
    profiler_logstream = memory_profiler.LogFile('memory_profiler_logs', True)
    ```

3. Apply the following decorator above any functions that need memory profiling. The decorator doesn't work directly on the trigger entrypoint `main()` method. You need to create subfunctions and decorate them. Also, due to a memory-profiler known issue, when applying to an async coroutine, the coroutine return value is always `None`.

    ```python
    @memory_profiler.profile(stream=profiler_logstream)
    ```

4. Test the memory profiler on your local machine by using Azure Functions Core Tools command `func host start`. When you invoke the functions, they should generate a memory usage report. The report contains file name, line of code, memory usage, memory increment, and the line content in it.

5. To check the memory profiling logs on an existing function app instance in Azure, you can query the memory profiling logs for recent invocations with [Kusto](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-query-overview) queries in Application Insights, Logs.

    ![Screenshot showing the query memory usage of a Python app in Application Insights.](<../../_media/application_insights_query_927522.png>)

    ```kusto
    traces
    | where timestamp > ago(1d)
    | where message startswith_cs "memory_profiler_logs:"
    | parse message with "memory_profiler_logs: " LineNumber "  " TotalMem_MiB "  " IncreMem_MiB "  " Occurrences "  " Contents
    | union (
        traces
        | where timestamp > ago(1d)
        | where message startswith_cs "memory_profiler_logs: Filename: "
        | parse message with "memory_profiler_logs: Filename: " FileName
        | project timestamp, FileName, itemId
    )
    | project timestamp, LineNumber=iff(FileName != "", FileName, LineNumber), TotalMem_MiB, IncreMem_MiB, Occurrences, Contents, RequestId=itemId
    | order by timestamp asc
    ```
