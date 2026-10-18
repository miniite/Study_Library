---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_hosted_skills/02_Initialize_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build an event-driven AI app with Azure Functions hosted skills - Initialize the project

[← Prerequisites](<01_Prerequisites.md>) · [Review the project →](<03_Review_the_project.md>) · section 2/6 of [Quickstart: Build an event-driven AI app with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to create and deploy an event-driven AI app that uses a model deployment, sandboxed execution, and optional MCP tools from a Microsoft 365 Outlook connector with Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `azd init` command to create a local project from the sample repository.

1. In Visual Studio Code, open a folder or workspace where you want to create your project.

1. In the terminal, run this `azd init` command:

    ```console
    azd init --template Azure-Samples/functions-quickstart-serverless-agents-azd -e serverless-agents
    ```

    This command pulls the project files from the [serverless agents sample repository](https://github.com/Azure-Samples/functions-quickstart-serverless-agents-azd) and initializes the project in the current folder. The `-e` flag names the current `azd` environment, which tracks deployment state and is used in Azure resource names.

1. Change to the project root directory:

    ```console
    cd functions-quickstart-serverless-agents-azd
    ```

1. Set the recipient email address used by the timer hosted skill. Later in this quickstart, you sign in to a Microsoft 365 account to authorize the Microsoft 365 Outlook connection that sends the email.

    ```console
    azd env set TO_EMAIL <recipient@example.com>
    ```

    Replace `<recipient@example.com>` with your own email address, or with another recipient allowed by your organization's email policies. Some organizations restrict connector-based email to internal recipients or block external recipients, so sending the test message to yourself is the most reliable option.

    > **Note**
    > Email delivery is optional in the sample. If you skip this setting, `azd up` doesn't create the Connector Namespace, Microsoft 365 Outlook connection, or managed MCP server. The timer hosted skill still runs and returns the digest in its final response so you can verify the run in logs or Application Insights.
