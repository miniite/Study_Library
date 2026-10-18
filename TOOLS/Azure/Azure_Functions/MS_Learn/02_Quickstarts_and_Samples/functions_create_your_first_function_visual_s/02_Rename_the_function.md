---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/02_Rename_the_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create your first C# function in Azure using Visual Studio - Rename the function

[← Prerequisites + Create a function app project](<01_Prerequisites_Create_a_function_ap.md>) · [Run the function locally →](<03_Run_the_function_locally.md>) · section 2/6 of [Quickstart: Create your first C# function in Azure using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - In this quickstart, you learn how to use Visual Studio to create and publish a C# HTTP triggered function to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `Function` method attribute sets the name of the function, which by default is generated as `Function1`. Since the tooling doesn't let you override the default function name when you create your project, take a minute to create a better name for the function class, file, and metadata.

1. In **File Explorer**, right-click the Function1.cs file and rename it to `HttpExample.cs`.

1. In the code, rename the Function1 class to `HttpExample`.

1. In the method named `Run`, rename the `Function` method attribute to `HttpExample`.

Your function definition should now look like the following code:

```csharp
[Function("HttpExample")]
public IActionResult Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequest req)
{
    _logger. LogInformation("C# HTTP trigger function processed a request.");
    return new OkObjectResult("Hello, functions");
}
```

Now that you've renamed the function, you can test it on your local computer.
