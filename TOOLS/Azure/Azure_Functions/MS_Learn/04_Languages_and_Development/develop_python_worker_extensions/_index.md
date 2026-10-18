---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/develop_python_worker_extensions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Python worker extensions for Azure Functions

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and publish worker extensions that let you inject middleware behavior into Python functions running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions](https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> Starting with Python 3.13, python worker extensions will no longer be supported.

Azure Functions lets you integrate custom behaviors as part of Python function execution. This feature enables you to create business logic that customers can easily use in their own function apps. Worker extensions are supported in both the v1 and v2 Python programming models.

In this tutorial, you'll learn how to: 
> [!div class="checklist"]
> * Create an application-level Python worker extension for Azure Functions. 
> * Consume your extension in an app the way your customers do. 
> * Package and publish an extension for consumption.

## Sections (read in order)

1. [Prerequisites + Create the Python Worker extension](<01_Prerequisites_Create_the_Python_Wo.md>)
2. [Consume your extension locally](<02_Consume_your_extension_locally.md>)
3. [Publish your extension](<03_Publish_your_extension.md>)
