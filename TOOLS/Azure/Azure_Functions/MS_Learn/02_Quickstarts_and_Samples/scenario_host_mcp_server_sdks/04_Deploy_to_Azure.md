---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_host_mcp_server_sdks/04_Deploy_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Host servers built with MCP SDKs on Azure Functions - Deploy to Azure

[← Test server by using GitHub Copilot](<03_Test_server_by_using_GitHub_Copilo.md>) · [Connect to the remote MCP server →](<05_Connect_to_the_remote_MCP_server.md>) · section 4/6 of [Quickstart: Host servers built with MCP SDKs on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to host servers built with Anthropic MCP SDKs on Azure Functions. This quickstart shows how to deploy MCP SDK based servers as custom handlers in Azure Functions, using serverless scale and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This project is configured to use the `azd up` command to deploy this project to a new function app in a Flex Consumption plan in Azure. The project includes a set of Bicep files that `azd` uses to create a secure deployment that follows best practices.

1. Sign in to Azure:

    ```bash
    azd auth login
    ```

1. Configure Visual Studio Code as a preauthorized client application:

    ```bash
    azd env set PRE_AUTHORIZED_CLIENT_IDS aebc6443-996d-45c2-90f0-388ff96faa56
    ```

    A preauthorized application can authenticate to and access your MCP server without requiring more consent prompts.

1. Run `azd up` to deploy the project to Azure:

    ```bash
    azd up
    ```

1. When prompted, provide these required deployment parameters:

    | Parameter | Description |
    | ---- | ---- |
    | _Azure subscription_ | Subscription in which your resources are created.|
    | _Azure location_ | Azure region in which to create the resource group that contains the new Azure resources. Only regions that currently support the Flex Consumption plan are shown.|
    
    After the command completes successfully, you see links to the resources you created and the endpoint for your deployed MCP server. Make a note of your function app name, which you need for the next section.

    >**Tip**
    >If an error occurs when running the `azd up` command, just rerun the command. You can run `azd up` repeatedly because it skips creating any resources that already exist. You can also call `azd up` again when deploying updates to your service.
