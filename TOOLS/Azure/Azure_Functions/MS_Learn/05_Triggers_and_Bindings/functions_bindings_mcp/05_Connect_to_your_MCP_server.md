---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp/05_Connect_to_your_MCP_server"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model Context Protocol bindings for Azure Functions overview - Connect to your MCP server

[← host.json settings](<04_host_json_settings.md>) · [overview ↑](<_index.md>) · section 5/5 of [Model Context Protocol bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how you can expose your functions as model context protocol (MCP) tools using bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To connect to the MCP server that your function app exposes, provide an MCP client with the appropriate endpoint and transport information. The following table shows the transports supported by the Azure Functions MCP extension, along with their corresponding connection endpoint.

| Transport | Endpoint |
| ----- | ----- |
| Streamable HTTP | `/runtime/webhooks/mcp` |
| Server-Sent Events (SSE)<sup>1</sup> | `/runtime/webhooks/mcp/sse` |

<sup>1</sup> Newer protocol versions deprecate the Server-Sent Events transport. Unless your client specifically requires it, use the Streamable HTTP transport instead.

When you host your function app in Azure, the extension requires the [system key](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>) named `mcp_extension` for the exposed endpoints. If you don't provide this key in the `x-functions-key` HTTP header or in the `code` query string parameter, your client receives a `401 Unauthorized` response. You can remove this requirement by setting the `system.webhookAuthorizationLevel` property in `host.json` to `Anonymous`. For more information, see the [host.json settings](#hostjson-settings) section.

You can retrieve the key by using any of the methods described in [Get your function access keys](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/04_Get_your_function_access_keys.md#get-your-function-access-keys>). The following example shows how to get the key by using the Azure CLI:

```azurecli
az functionapp keys list --resource-group <RESOURCE_GROUP> --name <APP_NAME> --query systemKeys.mcp_extension --output tsv
```

MCP clients accept this configuration in various ways. Consult the documentation for your chosen client. The following example shows an `mcp.json` file like you might use to [configure MCP servers for GitHub Copilot in Visual Studio Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers#_configuration-format). The example sets up two servers, both using the Streamable HTTP transport. The first server is for local testing with the Azure Functions Core Tools. The second server is for a function app hosted in Azure. The configuration takes input parameters for which Visual Studio Code prompts you when you first run the remote server. By using inputs, you ensure that secrets like the system key aren't saved to the file and checked into source control.

```json
{
    "inputs": [
        {
            "type": "promptString",
            "id": "functions-mcp-extension-system-key",
            "description": "Azure Functions MCP Extension System Key",
            "password": true
        },
        {
            "type": "promptString",
            "id": "functionapp-host",
            "description": "The host domain of the function app."
        }
    ],
    "servers": {
        "local-mcp-function": {
            "type": "http",
            "url": "http://localhost:7071/runtime/webhooks/mcp"
        },
        "remote-mcp-function": {
            "type": "http",
            "url": "https://${input:functionapp-host}/runtime/webhooks/mcp",
            "headers": {
                "x-functions-key": "${input:functions-mcp-extension-system-key}"
            }
        }
    }
}
```

## Related articles

- [Create a tool endpoint in your remote MCP server](<../functions_bindings_mcp_tool_trigger/_index.md>) 
- [Create a resource endpoint in your remote MCP server](<../functions_bindings_mcp_resource_trigger/_index.md>)
- [Build an MCP Apps server using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_mcp_apps/_index.md>)
- [Configure built-in MCP server authorization][authorization]

[authorization]: ../app-service/configure-authentication-mcp.md?toc=/azure/azure-functions/toc.json
