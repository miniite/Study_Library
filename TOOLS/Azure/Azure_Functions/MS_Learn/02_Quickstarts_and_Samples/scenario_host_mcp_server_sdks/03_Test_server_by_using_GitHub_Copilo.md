---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_host_mcp_server_sdks/03_Test_server_by_using_GitHub_Copilo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Host servers built with MCP SDKs on Azure Functions - Test server by using GitHub Copilot

[← Get started with a sample project](<02_Get_started_with_a_sample_project.md>) · [Deploy to Azure →](<04_Deploy_to_Azure.md>) · section 3/6 of [Quickstart: Host servers built with MCP SDKs on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to host servers built with Anthropic MCP SDKs on Azure Functions. This quickstart shows how to deploy MCP SDK based servers as custom handlers in Azure Functions, using serverless scale and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To verify your server by using GitHub Copilot in Visual Studio Code, follow these steps: 

1. Open the `mcp.json` file in the `.vscode` directory.

1. Start the server by selecting the **Start** button above the `local-mcp-server` configuration.

1. In the Copilot **Chat** window, make sure that the **Agent** model is selected, select the **Configure tools** icon, and verify that `MCP Server:local-mcp-server` is enabled in the chat.

1. Run this prompt in chat:

    ```copilot-prompt
    Return the weather forecast for New York City using #local-mcp-server
    ```

    Copilot should call one of the weather tools to help answer this question. When prompted to run the tool, select **Allow in this Workspace** so you don't have to keep regranting this permission. 

After you verify the tool functionality locally, you can stop the server and deploy the project code to Azure.
