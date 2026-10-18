---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_mcp_apps/03_Build_the_MCP_Apps_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build MCP Apps using Azure Functions - Build the MCP Apps UI

[← Initialize the project](<02_Initialize_the_project.md>) · [Verify by using GitHub Copilot →](<04_Verify_by_using_GitHub_Copilot.md>) · section 3/6 of [Quickstart: Build MCP Apps using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to create and deploy an MCP App that returns interactive UI using Azure Functions. This quickstart uses the Azure Developer CLI to deploy an MCP App project that enables AI clients to access tools with rich interactive interfaces hosted on Azure's Flex Consumption plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MCP Apps weather tool includes a frontend application that you must build before running the project.

1. In the terminal, go to the UI app folder and build the application:

    ```console
    cd src/McpWeatherApp/app
    npm install
    npm run build
    cd ../
    ```

1. In the terminal, go to the UI app folder and build the application:

    ```console
    cd samples/McpWeatherApp/app
    npm install
    npm run build
    cd ..
    ```

1. In the terminal, go to the UI app folder and build the application:

    ```console
    cd src/McpWeatherApp/app
    npm install
    npm run build
    cd ../../..
    ```

1. In the terminal, go to the UI app folder and build the application:

    ```console
    cd src/app
    npm install
    npm run build
    cd ../..
    ```

1. In the terminal, go to the UI app folder and build the application:

    ```console
    cd mcp-weather-app/src/app
    npm install
    npm run build
    cd ../../..
    ```

## Run your MCP server locally

When prompted, select **src/McpWeatherApp**. You see this prompt because there are two projects in the solution, and the other project isn't used by this article.
In a terminal window, make sure you're in the `samples/McpWeatherApp` project folder.
Visual Studio Code integrates with [Azure Functions Core tools](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local) to let you run this project on your local development computer. To start your Functions app locally, press <kbd>F5</kbd> or select the **Run and Debug** icon in the left-hand side Activity bar.

The **Terminal** panel displays the output from Core Tools. Your app starts in the **Terminal** panel, and you can see the names of the functions running locally.
