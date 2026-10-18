---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_hosted_skills/05_Use_the_debug_chat_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build an event-driven AI app with Azure Functions hosted skills - Use the debug chat UI

[← Authorize the connection](<04_Authorize_the_connection.md>) · [Monitor the execution →](<06_Monitor_the_execution.md>) · section 5/6 of [Quickstart: Build an event-driven AI app with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to create and deploy an event-driven AI app that uses a model deployment, sandboxed execution, and optional MCP tools from a Microsoft 365 Outlook connector with Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The sample includes a chat-hosted skill that uses Python code execution through the Azure Container Apps dynamic session pool. The chat UI is a debug surface for testing the deployed app.

After `azd up` completes, open the function app endpoint shown in the deployment output, and then go to `/agents/main/`. When the chat UI loads, it prompts for a function key so it can call the chat endpoint.

Get the default function key for the app:

```console
az functionapp keys list \
  --resource-group <RESOURCE_GROUP> \
  --name <FUNCTION_APP_NAME> \
  --query "functionKeys.default" \
  --output tsv
```

Paste the returned key into the chat UI prompt.

Try asking the chat-hosted skill a question that benefits from current public information or code execution. For example, ask `What's the weather in Seattle right now?` or `Compare the current weather in Seattle and New York.`

The chat-hosted skill doesn't use the Microsoft 365 Outlook managed MCP server. The timer-triggered blog summary hosted skill uses email delivery.

## Run the timer-hosted skill on demand

The hosted skill runs automatically on its timer schedule. To test it immediately, manually run the timer-triggered function from the Azure portal.

1. In the [Azure portal](https://portal.azure.com), open the function app created by `azd`.

1. In the **Overview** pane, select **Functions**, and then select the timer-triggered function named `daily_microsoft_blog_summary`.

1. Select **Code + Test**.

1. Select **Logs** to open the log stream for this function.

1. Select **Test/Run**, leave the request body as `{}`, and then select **Run**.

The request returns an accepted response, and the function execution starts in the background.
