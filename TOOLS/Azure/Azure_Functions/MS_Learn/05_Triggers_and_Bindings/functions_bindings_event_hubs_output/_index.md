---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_hubs_output"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Hubs output binding for Azure Functions

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to write messages to Azure Event Hubs streams using Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to work with [Azure Event Hubs](https://learn.microsoft.com/en-us/azure/azure-functions/../event-hubs/event-hubs-about) bindings for Azure Functions. Azure Functions supports trigger and output bindings for Event Hubs.

For information on setup and configuration details, see the [overview](<../functions_bindings_event_hubs/_index.md>).

Use the Event Hubs output binding to write events to an event stream. You must have send permission to an event hub to write events to it.

Make sure the required package references are in place before you try to implement an output binding.

> **Important**
> This article uses tabs to support multiple versions of the Node.js programming model. The v4 model is generally available and is designed to have a more flexible and intuitive experience for JavaScript and TypeScript developers. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).
Azure Functions supports two programming models for Python. The way that you define your bindings depends on your chosen programming model.

**v2**
The Python v2 programming model lets you define bindings using decorators directly in your Python function code. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

**v1**
The Python v1 programming model requires you to define bindings in a separate *function.json* file in the function folder. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

---

This article supports both programming models.

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Attributes](<02_Attributes.md>)
3. [Annotations](<03_Annotations.md>)
4. [Configuration](<04_Configuration.md>)
5. [Usage](<05_Usage.md>)
6. [Connections](<06_Connections.md>)
