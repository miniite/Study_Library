---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_mcp_apps/02_Initialize_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build MCP Apps using Azure Functions - Initialize the project

[← Prerequisites](<01_Prerequisites.md>) · [Build the MCP Apps UI →](<03_Build_the_MCP_Apps_UI.md>) · section 2/6 of [Quickstart: Build MCP Apps using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to create and deploy an MCP App that returns interactive UI using Azure Functions. This quickstart uses the Azure Developer CLI to deploy an MCP App project that enables AI clients to access tools with rich interactive interfaces hosted on Azure's Flex Consumption plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Azure Developer CLI to create an Azure Functions code project from a template.
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template remote-mcp-functions-dotnet -e mcpweather-dotnet
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/remote-mcp-functions-dotnet) and initializes the project in a new folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in names of the resources you create in Azure.

1. Change to the project directory:

    ```console
    cd remote-mcp-functions-dotnet
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template remote-mcp-functions-typescript -e mcpweather-ts
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/remote-mcp-functions-typescript) and initializes the project in a new folder. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in the names of the resources you create in Azure.

1. Change to the project directory:

    ```console
    cd remote-mcp-functions-typescript
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template remote-mcp-functions-javascript -e mcpweather-js
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/remote-mcp-functions-javascript) and initializes the project in a new folder. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in names of the resources you create in Azure.

1. Change to the project directory:

    ```console
    cd remote-mcp-functions-javascript
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template remote-mcp-functions-python -e mcpweather-python
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/remote-mcp-functions-python) and initializes the project in a new folder. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in the names of the resources you create in Azure.

1. Change to the project directory:

    ```console
    cd remote-mcp-functions-python
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template remote-mcp-functions-java -e mcpweather-java
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/remote-mcp-functions-java) and initializes the project in a new folder. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in names of the resources you create in Azure.

1. Change to the project directory:

    ```console
    cd remote-mcp-functions-java
    ```
3. Open the project in Visual Studio Code:

    ```console
    code .
    ```

## Start the storage emulator

Use the Azurite emulator to simulate an Azure Storage account connection when running your code project locally.

1. If you haven't already, [install Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite#install-azurite).

1. Press <kbd>F1</kbd>. In the command palette, search for and run the command `Azurite: Start` to start the local storage emulator.
