---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_real_time_events_processing/02_Initialize_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Process real-time events by using Azure Functions - Initialize the project

[← Prerequisites](<01_Prerequisites.md>) · [Create and activate a virtual environment →](<03_Create_and_activate_a_virtual_envi.md>) · section 2/6 of [Quickstart: Process real-time events by using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a real-time event processing project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-real-time-events-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `azd init` command to create a local Azure Functions code project from a template.
 
In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
```console
azd init --template functions-quickstart-dotnet-azd-eventhub -e eventhub-dotnet
```

This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventhub) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure. 
In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
```console
azd init --template functions-quickstart-typescript-azd-eventhub -e eventhub-ts
```

This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventhub) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure.
In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
```console
azd init --template functions-quickstart-python-azd-eventhub -e eventhub-py
```
    
This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventhub) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure.
