---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_csharp/14_Convert_a_C_script_app_to_a_C_proj"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions legacy C# script (.csx) developer reference - Convert a C# script app to a C# project

[← Binding at runtime](<13_Binding_at_runtime.md>) · [Binding configuration and examples - Blob trigger →](<15_Binding_configuration_and_examples.md>) · section 14/48 of [Azure Functions legacy C# script (.csx) developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/48)** - Understand how to develop Azure Functions using C# script.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The easiest way to convert a C# script function app to a compiled C# class library project is to start with a new project. You can then, for each function, migrate the code and configuration from each run.csx file and function.json file in a function folder to a single new .cs class library code file. For example, when you have a C# script function named `HelloWorld` you'll have two files: `HelloWorld/run.csx` and `HelloWorld/function.json`. For this function, you create a code file named `HelloWorld.cs` in your new class library project.

If you are using C# scripting for portal editing, you can [download the app content to your local machine](<../../08_Deployment_and_Integration/deployment_zip_push/09_Download_your_function_app_files.md#download-your-function-app-files>). Choose the **Site content** option instead of **Content and Visual Studio project**. You don't need to generate a project, and don't include application settings in the download. You're defining a new development environment, and this environment shouldn't have the same permissions as your hosted app environment.

These instructions show you how to convert C# script functions (which run in-process with the Functions host) to C# class library functions that run in an [isolated worker process](<../dotnet_isolated_process_guide/_index.md>).

1. Complete the **Create a functions app project** section from your preferred quickstart:
   
   ### [Azure CLI](#tab/azure-cli)
   [Create a C# function in Azure from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/03_Create_a_local_code_project_and_fu.md#create-a-local-code-project-and-function>)
   ### [Visual Studio](#tab/vs)
   [Create your first C# function in Azure using Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>)
   ### [Visual Studio Code](#tab/vs-code) 
   [Create your first C# function in Azure using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)

   ---
    
2. If your original C# script code includes an `extensions.csproj` file or any `function.proj` files, copy the package references from these file and add them to the new project's `.csproj` file in the same `ItemGroup` with the Functions core dependencies.

    >**Tip**
    >Conversion provides a good opportunity to update to the latest versions of your dependencies. Doing so may require additional code changes in a later step.

1. Copy the contents of the original `host.json` file into the new project's `host.json` file, except for the `extensionBundles` section (compiled C# projects don't use [extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>) and you must explicitly add references to all extensions used by your functions). When merging host.json files, remember that the [`host.json`](<../../11_Reference/functions_host_json/_index.md>) schema is versioned, with most apps using version 2.0. The contents of the `extensions` section can differ based on specific versions of the binding extensions used by your functions. See individual extension reference articles to learn how to correctly configure the host.json for your specific versions.

1. For any [shared files referenced by a `#load` directive](#reusing-csx-code), create a new `.cs` file for each of these shared references. It's simplest to create a new `.cs` file for each shared class definition. If there are static methods without a class, you need to define new classes for these methods.

1. Perform the following tasks for each `<FUNCTION_NAME>` folder in your original project:

    1. Create a new file named `<FUNCTION_NAME>.cs`, replacing `<FUNCTION_NAME>` with the name of the folder that defined your C# script function. You can create a new function code file from one of the trigger-specific templates in the following way:
        ### [Azure CLI](#tab/azure-cli)
        Using the `func new --name <FUNCTION_NAME>` command and choosing the correct trigger template at the prompt.
        ### [Visual Studio](#tab/vs)
        Following [Add a function to your project](<../functions_develop_vs/04_Add_a_function_to_your_project.md#add-a-function-to-your-project>) in the Visual Studio guide.
        ### [Visual Studio Code](#tab/vs-code) 
        Following [Add a function to your project](<../functions_develop_vs_code/03_Add_a_function_to_your_project.md#add-a-function-to-your-project>) in the Visual Studio Code guide.
        
        ---
    1. Copy the `using` statements from your `run.csx` file and add them to the new file. You do not need any `#r` directives.
    1. For any `#load` statement in your `run.csx` file, add a new `using` statement for the namespace you used for the shared code.
    1. In the new file, define a class for your function under the namespace you are using for the project.
    1. Create a new method named `RunHandler` or something similar. This new method serves as the new entry point for the function.
    1. Copy the static method that represents your function, along with any functions it calls, from `run.csx` into your new class as a second method. From the new method you created in the previous step, call into this static method. This indirection step is helpful for navigating any differences as you continue the upgrade. You can keep the original method exactly the same and simply control its inputs from the new context. You may need to create parameters on the new method which you then pass into the static method call. After you have confirmed that the migration has worked as intended, you can remove this extra level of indirection.
    1. For each binding in the `function.json` file, add the corresponding attribute to your new method. To quickly find binding examples, see [Manually add bindings based on examples](<../add_bindings_existing_function/_index.md>).
    1. Add any extension packages required by the bindings to your project, if you haven't already done so.
     
1. Recreate any application settings required by your app in the `Values` collection of the [local.settings.json file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).
 
1. Verify that your project runs locally:

      ### [Azure CLI](#tab/azure-cli)
      Use `func start` to run your app from the command line. For more information, see [Run functions locally](<../functions_run_local/_index.md>).
      ### [Visual Studio](#tab/vs)
      Follow the [Run functions locally](<../functions_develop_vs/06_Run_functions_locally.md#run-functions-locally>) section of the Visual Studio guide.
      ### [Visual Studio Code](#tab/vs-code) 
      Follow the [Run functions locally](<../functions_develop_vs_code/10_Run_functions.md#run-functions-locally>) section of the Visual Studio Code guide.
      
      ---
   
1. Publish your project to a new function app in Azure:

      ### [Azure CLI](#tab/azure-cli)
      [Create your Azure resources](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/07_Create_supporting_Azure_resources.md#create-supporting-azure-resources-for-your-function>) and deploy the code project to Azure by using the `func azure functionapp publish <APP_NAME>` command. For more information, see [Deploy project files](<../functions_run_local/_index.md>).
      ### [Visual Studio](#tab/vs)
      Follow the [Publish to Azure](<../functions_develop_vs/07_Publish_to_Azure.md#publish-to-azure>) section of the Visual Studio guide.
      ### [Visual Studio Code](#tab/vs-code) 
      Follow the [Create Azure resources](<../functions_develop_vs_code/_index.md>) section of the Visual Studio Code guide.
      
      ---
    
### Example function conversion

This section shows an example of the migration for a single function.

The original function in C# scripting has two files:
- `HelloWorld/function.json`
- `HelloWorld/run.csx`

The contents of `HelloWorld/function.json` are:

```json
{
  "bindings": [
    {
      "authLevel": "FUNCTION",
      "name": "req",
      "type": "httpTrigger",
      "direction": "in",
      "methods": [
        "get",
        "post"
      ]
    },
    {
      "name": "$return",
      "type": "http",
      "direction": "out"
    }
  ]
}
```

The contents of `HelloWorld/run.csx` are:

```csharp
#r "Newtonsoft.Json"

using System.Net;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Primitives;
using Newtonsoft.Json;

public static async Task<IActionResult> Run(HttpRequest req, ILogger log)
{
    log.LogInformation("C# HTTP trigger function processed a request.");

    string name = req.Query["name"];

    string requestBody = await new StreamReader(req.Body).ReadToEndAsync();
    dynamic data = JsonConvert.DeserializeObject(requestBody);
    name = name ?? data?.name;

    string responseMessage = string.IsNullOrEmpty(name)
        ? "This HTTP triggered function executed successfully. Pass a name in the query string or in the request body for a personalized response."
                : $"Hello, {name}. This HTTP triggered function executed successfully.";

            return new OkObjectResult(responseMessage);
}
```

After migrating to the isolated worker model with ASP.NET Core integration, these are replaced by a single `HelloWorld.cs`:

```csharp
using System.Net;
using Microsoft.Azure.Functions.Worker;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;
using Microsoft.AspNetCore.Routing;
using Microsoft.Extensions.Primitives;
using Newtonsoft.Json;

namespace MyFunctionApp
{
    public class HelloWorld
    {
        private readonly ILogger _logger;

        public HelloWorld(ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger<HelloWorld>();
        }

        [Function("HelloWorld")]
        public async Task<IActionResult> RunHandler([HttpTrigger(AuthorizationLevel.Function, "get")] HttpRequest req)
        {
            return await Run(req, _logger);
        }

        // From run.csx
        public static async Task<IActionResult> Run(HttpRequest req, ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a request.");

            string name = req.Query["name"];

            string requestBody = await new StreamReader(req.Body).ReadToEndAsync();
            dynamic data = JsonConvert.DeserializeObject(requestBody);
            name = name ?? data?.name;

            string responseMessage = string.IsNullOrEmpty(name)
                ? "This HTTP triggered function executed successfully. Pass a name in the query string or in the request body for a personalized response."
                        : $"Hello, {name}. This HTTP triggered function executed successfully.";

            return new OkObjectResult(responseMessage);
        }
    }
}
```
