---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_custom_handlers/04_Deploying"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions custom handlers - Deploying

[← Examples](<03_Examples.md>) · [Troubleshooting and support →](<05_Troubleshooting_and_support.md>) · section 4/5 of [Azure Functions custom handlers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn to use Azure Functions with any language or runtime version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers](https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can deploy a custom handler to every Azure Functions hosting option. If your handler requires operating system or platform dependencies (such as a language runtime), you might need to use a [custom container](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>).

When you create a function app in Azure for custom handlers, select .NET Core as the stack. 

To deploy a custom handler app by using Azure Functions Core Tools, run the following command.

```bash
func azure functionapp publish $functionAppName
```

> **Note**
> Ensure all files required to run your custom handler are in the folder and included in the deployment. If your custom handler is a binary executable or has platform-specific dependencies, ensure these files match the target deployment platform.

## Restrictions

- The custom handler web server needs to start within 60 seconds.

## Samples

For examples of how to implement functions in a variety of different languages, see the [custom handler samples GitHub repo](https://github.com/Azure-Samples/functions-custom-handlers).
