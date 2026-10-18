---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_local/04_Triggers_and_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code and test Azure Functions locally - Triggers and bindings

[← Local project files](<03_Local_project_files.md>) · [HTTP test tools →](<05_HTTP_test_tools.md>) · section 4/7 of [Code and test Azure Functions locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to code and test Azure Functions on your local computer before you run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you develop your functions locally, consider trigger and binding behaviors. For HTTP triggers, you can call the HTTP endpoint on the local computer by using `http://localhost/`. For non-HTTP triggered functions, use several options to run locally:

+ You can use connection strings that target live Azure services to test bindings during local development. Add the appropriate connection string settings in the `Values` array in the local.settings.json file. When you do this, local executions during testing might affect your production services. Instead, consider setting up separate live services to use during development and testing, and then switch to different services during production.
+ For storage-based triggers, use a [local storage emulator](#local-storage-emulator).
+ Run non-HTTP trigger functions manually by using special administrator endpoints. For more information, see [Manually run a non-HTTP-triggered function](<../functions_manually_run_non_http.md>). 

During local testing, you must run the host provided by the local Functions runtime (`func.exe`) locally. For more information, see [Azure Functions Core Tools](<../functions_run_local/_index.md>) or [Azure Functions CLI](<../functions_cli_develop_local.md>).
