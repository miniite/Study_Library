---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_mcp_tutorial/09_Connect_to_server"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Host an MCP server on Azure Functions - Connect to server

[← Enable built-in MCP authentication in Azure portal](<08_Enable_built_in_MCP_authentication.md>) · [Alternative: Manually configure built-in authentication →](<10_Alternative_Manually_configure_bui.md>) · section 9/11 of [Tutorial: Host an MCP server on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Host your MCP server on Azure Functions with ease. Learn to configure endpoints, enable authentication, and deploy scalable serverless solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you select **Connect** in the pop-up after deployment, Visual Studio Code populates `.vscode/mcp.json` with server connection information. 

If you miss that step, you can also open **Output** (`Ctrl/Cmd+Shift+U`) to find the in-line connection button at the end of deployment logs. 

You can also manually add connection information:

1. Get the server domain by running the following command:

    ```shell
    az functionapp show --name <FUNCTION_APP_NAME> --resource-group <RESOURCE_GROUP_NAME> --query "defaultHostName" --output tsv
    ```
1. In Visual Studio Code, open command palette, search for and run the **MCP: Add Server...** command, and then follow these prompts:

    ### [MCP extension server](#tab/mcp-extension)

    | Prompt | Suggestion |
    | --- | --- |
    | Type of server to be added | **HTTP** |
    | URL of your MCP server | `https://<FUNCTION_APP_NAME>.azurewebsites.net/runtime/webhooks/mcp` |
    | **Server name** | **remote-mcp-server** |
    | Where to install the server | **Workspace** |

    ### [Self-hosted server](#tab/self-hosted)
    
    | Prompt | Suggestion |
    | --- | --- |
    | Type of server to be added | **HTTP** |
    | URL of your MCP server | `https://<FUNCTION_APP_NAME>.azurewebsites.net/mcp` |
    | **Server name** | **remote-mcp-server** |
    | Where to install the server | **Workspace** |

    ---

1. Visual Studio Code opens the `mcp.json` setting file for you. 

Follow the instructions in the next section to connect to server depending on how you configured the authentication.

### With built-in MCP auth

1. Start the remote server by selecting the **Start** button above the server name. 

1. When prompted about authentication with Microsoft, select **Allow**, then sign in with your email (the one used to log into Azure portal). 

1. When you successfully connect to the server, you see the number of tools available above the server name. 

1. Open Visual Studio Code Copilot chat in agent mode, then ask a question. For example, `Greet with #your-remote-mcp-server-name`.

1. Stop server when finish testing.

To understand in detail what happens when Visual Studio Code tries to connect to the remote MCP server, see [Server authorization protocol](#server-authorization-protocol). 

### With access key

If you don't enable built-in MCP auth, your server should be using Functions access key by default. Include the access key in the request header of your server registration. 

**MCP extension server**
The `./vscode/mcp.json` file should look like the following example: 

```json
{
	"servers": {
		"remote-mcp-server": {
			"type": "http",
			"url": "https://${input:functionapp-domain}/runtime/webhooks/mcp",
			"headers": {
				"x-functions-key": "${input:functions-key}"
			}
		}
	},
	"inputs": [
		{
			"type": "promptString",
			"id": "functions-key",
			"description": "Functions App Key",
			"password": true
		},
		{
			"type": "promptString",
			"id": "functionapp-domain",
			"description": "The domain of the function app.",
			"password": false
		}
	]
}
```

To find the access key, go to the Function app on Azure portal. On the left menu, find **Functions -> App keys**. Under the System keys section, find the one named _mcp_extension_. 

**Self-hosted server**
The `./vscode/mcp.json` file should look like the following example: 

```json
{
	"servers": {
		"remote-mcp-server": {
			"type": "http",
			"url": "https://${input:functionapp-domain}/mcp",
			"headers": {
				"x-functions-key": "${input:functions-key}"
			}
		}
	},
	"inputs": [
		{
			"type": "promptString",
			"id": "functions-key",
			"description": "Functions App Key",
			"password": true
		},
		{
			"type": "promptString",
			"id": "functionapp-domain",
			"description": "The domain of the function app.",
			"password": false
		}
	]
}
```

To find the access key, go to the Function app on Azure portal. On the left menu, find **Functions -> App keys**. Under the **Host keys (all functions)** section, find the key named _default_. 

---

>**Tip**
> To see connection logs, go to the server name, then select **More** > **Show Output**. For more details on the interaction between the client (Visual Studio Code) and the remote MCP server, select the gear icon and pick **Trace**. 
>
> ![Screenshot of the MCP server settings showing the _Trace_ log level being selected. ](<../../_media/trace_log_setting_2bf5e3.png>)

## Configure Microsoft Foundry agent to use your tools

You can configure a Foundry agent to use the tools in your server, not just Copilot in VS Code. For step-by-step instructions, see [Use Azure Functions MCP servers as tools in Microsoft Foundry](<../../09_AI_and_MCP/functions_mcp_foundry_tools/_index.md>).

## Register server in Azure API Center

Consider registering your MCP server in Azure API Center to maintain a private inventory of remote MCP servers that are easily discoverable across your organization. For step-by-step instructions, see [Register MCP servers hosted in Azure Functions in Azure API Center](<../../09_AI_and_MCP/register_mcp_server_api_center.md>).
