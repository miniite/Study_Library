---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_sendgrid"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions SendGrid bindings

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Functions SendGrid bindings reference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to send email by using [SendGrid](https://sendgrid.com/docs/User_Guide/index.html) bindings in Azure Functions. Azure Functions supports an output binding for SendGrid.

This is reference information for Azure Functions developers. If you're new to Azure Functions, start with the following resources:

* [Azure Functions developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference)
* [Create your first function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/how-to-create-function-vs-code)

* C# developer references:
    * [In-process class library](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library)
    * [Isolated worker process class library](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide)
    * [C# script](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-csharp)
* [Create your first function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/how-to-create-function-vs-code)

* [JavaScript developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node)
* [Create your first function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/how-to-create-function-vs-code)

* [TypeScript developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node)
* [Create your first function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/how-to-create-function-azure-cli)

* [Java developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-java)
* [Create your first function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/how-to-create-function-vs-code)

* [Python developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python)
* [Create your first function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/how-to-create-function-vs-code)

* [PowerShell developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-powershell)
* [Azure Functions triggers and bindings concepts](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-triggers-bindings)

* [Code and test Azure Functions locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local)

## Sections (read in order)

1. [Install extension](<01_Install_extension.md>)
2. [Install bundle](<02_Install_bundle.md>)
3. [Example](<03_Example.md>)
4. [Attributes](<04_Attributes.md>)
5. [Annotations](<05_Annotations.md>)
6. [Configuration](<06_Configuration.md>)
