---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_blob_storage_events/02_Initialize_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to blob storage events by using Azure Functions - Initialize the project

[← Prerequisites](<01_Prerequisites.md>) · [Add the local.settings.json file →](<03_Add_the_local_settings_json_file.md>) · section 2/8 of [Quickstart: Respond to blob storage events by using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure Functions. The project features a Blob Storage trigger that runs in response to blob storage events.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Azure Developer CLI (`azd`) to create a local Azure Functions code project from a template.

1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-dotnet-azd-eventgrid-blob -e blobevents-dotnet
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventgrid-blob) and initializes the project in a new folder.

1. Change to the project directory:

    ```console
    cd functions-quickstart-dotnet-azd-eventgrid-blob
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-python-azd-eventgrid-blob -e blobevents-python
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventgrid-blob) and initializes the project in a new folder.

1. Change to the project directory:

    ```console
    cd functions-quickstart-python-azd-eventgrid-blob
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-typescript-azd-eventgrid-blob -e blobevents-typescript
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob) and initializes the project in a new folder.

1. Change to the project directory:

    ```console
    cd functions-quickstart-typescript-azd-eventgrid-blob
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-java-azd-eventgrid-blob -e blobevents-java
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventgrid-blob) and initializes the project in a new folder.

1. Change to the project directory:

    ```console
    cd functions-quickstart-java-azd-eventgrid-blob
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-powershell-azd-eventgrid-blob -e blobevents-powershell
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventgrid-blob) and initializes the project in a new folder.

1. Change to the project directory:

    ```console
    cd functions-quickstart-powershell-azd-eventgrid-blob
    ```

In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

3. Open the project in Visual Studio Code:

    ```console
    code .
    ```
