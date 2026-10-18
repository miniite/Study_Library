---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_host_mcp_server_sdks/02_Get_started_with_a_sample_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Host servers built with MCP SDKs on Azure Functions - Get started with a sample project

[← Prerequisites](<01_Prerequisites.md>) · [Test server by using GitHub Copilot →](<03_Test_server_by_using_GitHub_Copilo.md>) · section 2/6 of [Quickstart: Host servers built with MCP SDKs on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to host servers built with Anthropic MCP SDKs on Azure Functions. This quickstart shows how to deploy MCP SDK based servers as custom handlers in Azure Functions, using serverless scale and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The easiest way to get started is to clone an MCP server sample project built with official MCP SDKs:

1. In Visual Studio Code, open a folder or workspace where you want to create your project.
2. In the Terminal, run this command to initialize the .NET sample:
 
    ```bash
    azd init --template mcp-sdk-functions-hosting-dotnet -e mcpsdkserver-dotnet
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/mcp-sdk-functions-hosting-dotnet) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in names of the resources you create in Azure.    

2. In the Terminal, run this command to initialize the TypeScript sample:
 
    ```bash
    azd init --template mcp-sdk-functions-hosting-node -e mcpsdkserver-node
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/mcp-sdk-functions-hosting-node) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in names of the resources you create in Azure.  
2. In the Terminal, run this command to initialize the Python sample:
 
    ```bash
    azd init --template mcp-sdk-functions-hosting-python -e mcpsdkserver-python
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/mcp-sdk-functions-hosting-python) and initializes the project in the current folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. It's also used in names of the resources you create in Azure.  

The code project template is for an MCP server with tools that access public weather APIs.

## Run the MCP server locally

Visual Studio Code integrates with [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) to let you run this project on your local development computer.

1. Open Terminal in the editor (``Ctrl+Shift+` ``)
2. In the root directory, run `func start` to start the server. The **Terminal** panel displays the output from Core Tools.
2. In the root directory, run `npm install` to install dependencies, then run `npm run build`. 
3. To start the server, run `func start`. 
2. In the root directory, run `uv run func start` to create virtual environment, install dependencies, and start the server.
