---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/14_FUNCTIONS_WORKER_RUNTIME"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - FUNCTIONS\_WORKER\_RUNTIME

[← FUNCTIONS\_REQUEST\_BODY\_SIZE\_LIMIT](<13_FUNCTIONS_REQUEST_BODY_SIZE_LIMIT.md>) · [MDMaxBackgroundUpgradePeriod →](<15_MDMaxBackgroundUpgradePeriod.md>) · section 14/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The language or language stack of the worker runtime to load in the function app. This value corresponds to the language being used in your application, for example, `python`. Starting with version 2.x of the Azure Functions runtime, a given function app can only support a single language.

|Key|Sample value|
|---|------------|
|FUNCTIONS\_WORKER\_RUNTIME|`node`|

Valid values:

| Value | Language/language stack |
|---|---|
| `dotnet` | [C# (class library)](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>)<br/>[C# (script)](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>) |
| `dotnet-isolated` | [C# (isolated worker process)](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) |
| `java` | [Java](<../../04_Languages_and_Development/functions_reference_java/_index.md>) |
| `node` | [JavaScript](<../../04_Languages_and_Development/functions_reference_node/_index.md>)<br/>[TypeScript](<../../04_Languages_and_Development/functions_reference_node/_index.md>) |
| `powershell` | [PowerShell](<../../04_Languages_and_Development/functions_reference_powershell/_index.md>) |
| `python` | [Python](<../../04_Languages_and_Development/functions_reference_python/_index.md>) |
| `custom` | [Other](<../../04_Languages_and_Development/functions_custom_handlers/_index.md>) |

## FUNCTIONS\_WORKER\_SHARED\_MEMORY\_DATA\_TRANSFER\_ENABLED

This setting enables the Python worker to use shared memory to improve throughput. Enable shared memory when your Python function app is hitting memory bottlenecks. 

|Key|Sample value|
|---|------------|
|FUNCTIONS_WORKER_SHARED_MEMORY_DATA_TRANSFER_ENABLED|`1`|

With this setting enabled, you can use the [DOCKER_SHM_SIZE](#docker_shm_size) setting to set the shared memory size. To learn more, see [Shared memory](https://github.com/Azure/azure-functions-python-worker/wiki/Shared-Memory).

## JAVA_APPLICATIONINSIGHTS_ENABLE_TELEMETRY

Indicates whether the Java worker process should output telemetry in an Open Telemetry format to the Application Insights endpoint. Setting this flag to `True` tells the Functions host to let the Java worker process stream OpenTelemetry logs directly, which prevents duplicate host-level entries. For more information, see [Configure application settings](<../../07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/_index.md>).

## JAVA_ENABLE_SDK_TYPES

Enables your function app to use native Azure SDK types in bindings.

>**Note**
>Support for binding to SDK types is currently in preview and limited to the Azure Blob Storage SDK. For more information, see [SDK types](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-java#sdk-types) in the Java reference article.

|Key|Sample value|
|---|------------|
|JAVA_ENABLE_SDK_TYPES|`true`|

For more information, see [SDK types](<../../04_Languages_and_Development/functions_reference_java/_index.md>) in the Java reference article.

## JAVA_OPTS

Used to customize the Java virtual machine (JVM) used to run your Java functions when running on a [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) or [Dedicated plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>). When running on a Consumption plan, instead use `languageWorkers__java__arguments`. For more information, see [Customize JVM](<../../04_Languages_and_Development/functions_reference_java/06_Customize_JVM.md#customize-jvm>).

## languageWorkers__java__arguments

Used to customize the Java virtual machine (JVM) used to run your Java functions when running on a [Consumption plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>). This setting does increase the cold start times for Java functions running in a Consumption plan. For a Premium or Dedicated plan, instead use `JAVA_OPTS`. For more information, see [Customize JVM](<../../04_Languages_and_Development/functions_reference_java/06_Customize_JVM.md#customize-jvm>).
