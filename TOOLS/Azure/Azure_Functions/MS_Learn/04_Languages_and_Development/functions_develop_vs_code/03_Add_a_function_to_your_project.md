---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs_code/03_Add_a_function_to_your_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions by using Visual Studio Code - Add a function to your project

[← Create an Azure Functions project](<02_Create_an_Azure_Functions_project.md>) · [Connect to services →](<04_Connect_to_services.md>) · section 3/16 of [Develop Azure Functions by using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/16)** - Learn how to develop and test Azure Functions by using the Azure Functions extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can add a new function to an existing project by using one of the predefined Functions trigger templates. To add a new function trigger, select F1 to open the command palette, then find and run the command **Azure Functions: Create Function**. Follow the prompts to choose your trigger type and define the required attributes of the trigger. If your trigger requires an access key or connection string to connect to a service, get that item ready before you create the function trigger.

This action adds a new C# class library (.cs) file to your project.
This action adds a new Java (.java) file to your project.
This action's results depend on the Node.js model version.

**v4**

+ A package.json file in the root folder.

+ A named .js file in the _src\functions_ folder, which contains both the function definition and your function code.

**v3**

Visual Studio Code creates a new folder in the project. The folder contains a new **function.json** file and the new JavaScript code file.

---
This action creates a new folder in the project. The folder contains a new **function.json** file and the new PowerShell code file.
This action's results depend on the Python model version.

**v2**

Visual Studio Code adds new function code either to the **function_app.py** file (default behavior) or to another Python file that you selected.

**v1**

Visual Studio Code creates a new folder in the project. The folder contains a new **function.json** file and the new Python code file.

---
