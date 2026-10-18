---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_mcp_tutorial/02_Create_your_MCP_server_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Host an MCP server on Azure Functions - Create your MCP server project

[← Prerequisites](<01_Prerequisites.md>) · [Start the MCP server locally →](<03_Start_the_MCP_server_locally.md>) · section 2/11 of [Tutorial: Host an MCP server on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Host your MCP server on Azure Functions with ease. Learn to configure endpoints, enable authentication, and deploy scalable serverless solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Visual Studio Code to locally create an MCP server project in your preferred language. 

1. In Visual Studio Code, press <kbd>F1</kbd> to open the command palette. Search for and run the command `Azure Functions: Create New Project...`.

1. Choose the directory location for your project workspace and choose **Select**. You should either create a new folder or choose an empty folder for the project workspace. Don't choose a project folder that is already part of a workspace.
3. Provide the following information at the prompts:

    ### [MCP extension server](#tab/mcp-extension)

    |Prompt|Selection|
    |--|--|
    |**Select a project type**|Choose `C#`.|
    |**Select a .NET runtime**|Choose `.NET 8.0 LTS`.|
    |**Select a template for your project's first function**|Choose `MCP Tool trigger`.|
    |**Provide a function name**|Type `McpTrigger`.|
    |**Provide a namespace** | Type `My.Functions`. |
    |**Authorization level**|Choose `FUNCTION`, which requires access key when connecting to the remote MCP server.|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ### [Self-hosted server](#tab/self-hosted)

    |Prompt|Selection|
    |--|--|
    |**Select a project type**|Choose `Self-hosted MCP server`.|
    |**Select a language for the MCP server**|Choose `C#`.|
    |**Include sample server code**|Choose `Yes`.|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    --- 
3. Provide the following information at the prompts:

    ### [MCP extension server](#tab/mcp-extension)

    |Prompt|Selection|
    |--|--|
    |**Select a project type**|Choose `TypeScript`.|
    |**Select a template for your project's first function**|Choose `MCP Tool trigger`.|
    |**Provide a function name**|Type `mcpToolTrigger`.|
    |**Authorization level**|Choose `FUNCTION`, which requires access key when connecting to the remote MCP server.|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ### [Self-hosted server](#tab/self-hosted)

    |Prompt|Selection|
    |--|--|
    |**Select a project type**|Choose `Self-hosted MCP server`.|
    |**Select a language for the MCP server**|Choose `TypeScript`.|
    |**Include sample server code**|Choose `Yes`.|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    --- 
3. Provide the following information at the prompts:

    ### [MCP extension server](#tab/mcp-extension)

    |Prompt|Selection|
    |--|--|
    |**Select a project type**| Choose `Python`.|
    |**Select a Python interpreter to create a virtual environment**| Choose your preferred Python interpreter. If an option isn't shown, type in the full path to your Python binary.|
    |**Select a template for your project's first function** | Choose `MCP Tool trigger`. |
    |**Name of the function you want to create**| Enter `mcp_trigger`.|
    |**Authorization level**| Choose `FUNCTION`, which requires access key when connecting to the remote MCP server.|
    |**Select how you would like to open your project** | Choose `Open in current window`.|

    ### [Self-hosted server](#tab/self-hosted)

    |Prompt|Selection|
    |--|--|
    |**Select a project type**|Choose `Self-hosted MCP server`.|
    |**Select a language for the MCP server**|Choose `Python`.|
    |**Include sample server code**|Choose `Yes`.|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ---

**MCP extension server**

Using this information, Visual Studio Code generates a code project for an MCP server trigger. You can view the local project files in the Explorer.

**Self-hosted server**

Self-hosted MCP servers run as [custom handlers](<../../04_Languages_and_Development/functions_custom_handlers/_index.md>) in Azure Functions. You can think of custom handlers as lightweight web servers that receive events from the Azure Functions host. 

Using this information, Visual Studio Code generates an MCP server project, which includes these required files: 

| File | Description |
| ----- | ----- |
| host.json | This file is required by the Azure Functions host to run the server as an MCP custom handler. |
| local.settings.json | This file is required by Azure Functions Core Tools to run the server locally. Core Tools provides a local version of the Functions runtime, and it uses this file for specifying required environment variables. |

The project also includes language specific implementation of a simple MCP server and files required by that language.

---
