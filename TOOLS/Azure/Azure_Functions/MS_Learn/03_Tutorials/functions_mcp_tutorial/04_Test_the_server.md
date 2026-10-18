---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_mcp_tutorial/04_Test_the_server"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Host an MCP server on Azure Functions - Test the server

[← Start the MCP server locally](<03_Start_the_MCP_server_locally.md>) · [Create the function app in Azure →](<05_Create_the_function_app_in_Azure.md>) · section 4/11 of [Tutorial: Host an MCP server on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Host your MCP server on Azure Functions with ease. Learn to configure endpoints, enable authentication, and deploy scalable serverless solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Open `.vscode/mcp.json`. The editor should add the server's connection info.  

1. Start the server by selecting the **Start** button above server name.

1. When you connect to the server, you see the number of tools available above the server name. 

1. Open Visual Studio Code Copilot chat in agent mode, then ask a question. For example, "Greet with #your-local-server-name". This question ensures Copilot uses the server to help answer the question. 

1. When Copilot requests to run a tool from the local MCP server, select **Allow**.

1. When you finish testing, disconnect from the server by selecting **Stop**, and press `Ctrl+C` to stop running it locally.

>**Tip**
>In the Copilot chat window, select the tool icon in the bottom to see the list of servers and tools available for the chat. Ensure the local MCP server is checked when testing.
