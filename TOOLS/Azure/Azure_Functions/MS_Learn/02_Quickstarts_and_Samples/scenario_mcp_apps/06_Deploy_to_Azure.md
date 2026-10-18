---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_mcp_apps/06_Deploy_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build MCP Apps using Azure Functions - Deploy to Azure

[← Review the code (optional)](<05_Review_the_code_optional.md>) · [overview ↑](<_index.md>) · section 6/6 of [Quickstart: Build MCP Apps using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to create and deploy an MCP App that returns interactive UI using Azure Functions. This quickstart uses the Azure Developer CLI to deploy an MCP App project that enables AI clients to access tools with rich interactive interfaces hosted on Azure's Flex Consumption plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This project is configured to use `azd` to deploy this project to a new function app in a Flex Consumption plan in Azure. The project includes a set of Bicep files that `azd` uses to create a secure deployment to a Flex Consumption plan that follows best practices.

1. In Visual Studio Code, press <kbd>F1</kbd> to open the command palette. Search for and run the command `Azure Developer CLI (azd): Package, Provision and Deploy (up)`. Then, sign in by using your Azure account.

1. When prompted, select these required deployment parameters:

   | Parameter | Description |
   | ---- | ---- |
   | _Azure subscription_ | Subscription in which your resources are created. |
   | _Azure location_ | Azure region in which to create the resource group that contains the new Azure resources. Only regions that currently support the Flex Consumption plan are shown. |
   | _vnetEnabled_ | `False` to skip creating virtual network resources, which simplifies the deployment. |

   After the command completes successfully, you see links to the resources you created.

This project is configured to use `azd` to deploy this project to a new function app in a Flex Consumption plan in Azure. The project includes a set of Bicep files that `azd` uses to create a secure deployment to a Flex Consumption plan that follows best practices.

1. In the Terminal, run this `azd env set` command:

    ```console
    azd env set DEPLOY_SERVICE weather
    ```

    This command sets the `DEPLOY_SERVICE` variable to provision `weather` app related resources

1. Run the `azd provision` command and supply the required parameters to provision resources:

    ```console
    azd provision
    ```

   | Parameter | Description |
   | ---- | ---- |
   | _Azure subscription_ | Subscription in which your resources are created. |
   | _Azure location_ | Azure region in which to create the resource group that contains the new Azure resources. Only regions that currently support the Flex Consumption plan are shown. |
   | _vnetEnabled_ | `False` to skip creating virtual network resources, which simplifies the deployment. |

   When prompted, pick your subscription, an Azure region for the resources, and choose `false` to skip creating virtual network resources to simplify the deployment.

1. Run the `azd deploy` command to deploy the `weather` app to Azure:

    ```console
    azd deploy --service weather
    ```

## Connect to your remote MCP server

Your MCP server is now running in Azure. The project template includes a `remote-mcp-function` entry in `.vscode/mcp.json` that's already configured to connect to your remote server. Because built-in MCP authorization is enabled by default, Visual Studio Code handles the OAuth sign-in flow automatically when you connect.

1. Get the function app name from your deployment by running this command in the terminal:

    ```console
    azd env get-value AZURE_FUNCTION_NAME
    ```

1. In `.vscode/mcp.json`, select **Start** above the `remote-mcp-function` configuration.

1. When prompted, enter the function app name from the previous step.

1. Visual Studio Code prompts you to sign in with Microsoft Entra. Follow the authentication prompts to authorize access to your remote MCP server.

## Verify your deployment

You can now have GitHub Copilot use your remote MCP tools just as you did locally, but now the code runs securely in Azure. Replay the same commands you used earlier to ensure everything works correctly.

## Clean up resources

When you're done working with your MCP server and related resources, use this command to delete the function app and its related resources from Azure to avoid incurring further costs:

```console
azd down 
```

## Next steps

> [!div class="nextstepaction"]
> [Configure built-in MCP server authorization](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-mcp)
