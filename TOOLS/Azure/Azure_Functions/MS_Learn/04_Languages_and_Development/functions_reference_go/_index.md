---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_go"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Go developer reference

**Learn page, split into 6 sections** · `article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to develop Go function apps for Azure Functions using the Go worker SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Go support for Azure Functions is currently in public preview. During preview, Go function apps are supported only on the [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan).

Azure Functions is a serverless compute service that you can use to run event-driven code without provisioning or managing infrastructure. The Go worker enables you to write Azure Functions natively in Go, with deep integration into the Azure Functions trigger ecosystem.

This guide helps you:
- Understand the Go programming model
- Create and structure your project code
- Work with triggers
- Deploy and run your app locally and in Azure

To learn more Azure Functions development in general, see the [Azure Functions developer reference](<../functions_reference/_index.md>).

## Sections (read in order)

1. [Getting started + Programming model](<01_Getting_started_Programming_model.md>)
2. [Project structure](<02_Project_structure.md>)
3. [Triggers](<03_Triggers.md>)
4. [HTTP triggers](<04_HTTP_triggers.md>)
5. [Run local](<05_Run_local.md>)
6. [Deployment](<06_Deployment.md>)
