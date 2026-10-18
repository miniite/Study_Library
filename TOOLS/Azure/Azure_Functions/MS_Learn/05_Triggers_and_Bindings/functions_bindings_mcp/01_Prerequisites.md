---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model Context Protocol bindings for Azure Functions overview - Prerequisites

[← overview](<_index.md>) · [Install extension →](<02_Install_extension.md>) · section 1/5 of [Model Context Protocol bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how you can expose your functions as model context protocol (MCP) tools using bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+ When you use the SSE transport, the MCP extension relies on Azure Queue storage provided by the [default host storage account](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/_index.md>) (`AzureWebJobsStorage`). When using identity-based connections, make sure that your function app has at least the equivalent of these role-based permissions in the host storage account: [Storage Queue Data Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-queue-data-contributor) and [Storage Queue Data Message Processor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-queue-data-message-processor).
+ When running locally, the MCP extension requires version 4.0.7030 of the [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>), or a later version.
+ Requires version 2.1.0 or later of the `Microsoft.Azure.Functions.Worker` package.
+ Requires version 1.0.0 or later of the `Azure.Functions.Sdk` project SDK.
