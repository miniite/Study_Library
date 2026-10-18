---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_host_mcp_server_sdks/05_Connect_to_the_remote_MCP_server"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Host servers built with MCP SDKs on Azure Functions - Connect to the remote MCP server

[← Deploy to Azure](<04_Deploy_to_Azure.md>) · [Review the code (optional) →](<06_Review_the_code_optional.md>) · section 5/6 of [Quickstart: Host servers built with MCP SDKs on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to host servers built with Anthropic MCP SDKs on Azure Functions. This quickstart shows how to deploy MCP SDK based servers as custom handlers in Azure Functions, using serverless scale and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your MCP server is now running in Azure. To connect GitHub Copilot to your remote server, configure it in your workspace settings.

1. In the `mcp.json` file, switch to the remote server by selecting **Stop** for the `local-mcp-server` configuration and **Start** on the `remote-mcp-server` configuration.

1. When prompted for **The domain of the function app**, enter the name of your function app you noted in the previous section. When prompted to authenticate to Microsoft, select **Allow** then choose your Azure account.

1. Verify the remote server by asking a question like:

    ```copilot-prompt
    Return the weather forecast for Seattle using #remote-mcp-server.
    ```

    Copilot calls one of the weather tools to answer the query.

> **Tip**
> You can see output of a server by selecting **More...** > **Show Output**. The output provides useful information about possible connection failures. You can also select the gear icon to change log levels to **Traces** to get more details on the interactions between the client (Visual Studio Code) and the server.
