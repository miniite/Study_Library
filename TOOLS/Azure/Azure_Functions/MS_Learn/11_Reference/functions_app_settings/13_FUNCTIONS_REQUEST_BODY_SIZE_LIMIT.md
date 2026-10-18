---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/13_FUNCTIONS_REQUEST_BODY_SIZE_LIMIT"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - FUNCTIONS\_REQUEST\_BODY\_SIZE\_LIMIT

[← FUNCTIONS\_NODE\_BLOCK\_ON\_ENTRY\_POINT\_ERROR](<12_FUNCTIONS_NODE_BLOCK_ON_ENTRY_POIN.md>) · [FUNCTIONS\_WORKER\_RUNTIME →](<14_FUNCTIONS_WORKER_RUNTIME.md>) · section 13/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sets the supported body size, in bytes, of requests sent to HTTP endpoints. This setting lets you restrict the amount of data sent to HTTP endpoints. By default, this setting is the maximum request size of 220,200,960 bytes across all plans. While you can reduce the body size, you can't increase it beyond the default maximum limit. For more information, see **Max request size** in the [service limits table](<../../01_Overview_and_Resources/functions_scale/06_Service_limits.md#service-limits>). 

If your application requires larger payloads, you should instead store the payload in Azure Blob storage and reference its URL in the blob container in the http request. You can also use the [Event Grid Blob trigger pattern](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>).

|Key|Sample value|
|---|------------|
| FUNCTIONS\_REQUEST\_BODY\_SIZE\_LIMIT |`100000000`|

This sample `FUNCTIONS_REQUEST_BODY_SIZE_LIMIT` value limits the message body in requests to 100 MB.

## FUNCTIONS\_V2\_COMPATIBILITY\_MODE

>**Important**
> This setting is no longer supported. It was originally provided to enable a short-term workaround for apps that targeted the v2.x runtime. They would be able to instead run on the v3.x runtime while it was still supported. All function apps must run on version 4.x of the Functions runtime: `FUNCTIONS_EXTENSION_VERSION=~4`. For more information, see [Azure Functions runtime versions overview](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).

## FUNCTIONS\_WORKER\_PROCESS\_COUNT

Specifies the maximum number of language worker processes, with a default value of `1`. The maximum value allowed is `10`. Function invocations are evenly distributed among language worker processes. Language worker processes are spawned every 10 seconds until the count set by `FUNCTIONS_WORKER_PROCESS_COUNT` is reached. Using multiple language worker processes isn't the same as [scaling](<../../01_Overview_and_Resources/functions_scale/_index.md>). Consider using this setting when your workload has a mix of CPU-bound and I/O-bound invocations. This setting applies to all language runtimes, except for .NET running in process (`FUNCTIONS_WORKER_RUNTIME=dotnet`).

|Key|Sample value|
|---|------------|
|FUNCTIONS\_WORKER\_PROCESS\_COUNT|`2`|
