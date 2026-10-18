---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs_code/02_Create_an_Azure_Functions_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions by using Visual Studio Code - Create an Azure Functions project

[← Prerequisites](<01_Prerequisites.md>) · [Add a function to your project →](<03_Add_a_function_to_your_project.md>) · section 2/16 of [Develop Azure Functions by using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/16)** - Learn how to develop and test Azure Functions by using the Azure Functions extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Functions extension lets you create the required function app project at the same time you create your first function. Use these steps to create an HTTP-triggered function in a new project. An [HTTP trigger](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook.md>) is the simplest function trigger template to demonstrate.

1. In Visual Studio Code, press <kbd>F1</kbd> to open the command palette. Search for and run the command `Azure Functions: Create New Project...`. Select the directory location for your project workspace, then choose **Select**. 

   You can either create a new folder or choose an empty folder for the project workspace, but don't choose a project folder that's already part of a workspace.   

   You can instead run the command `Azure Functions: Create New Containerized Project...` to also get a Dockerfile generated for the project.

1. When prompted, **Select a language** for your project. If necessary, choose a specific language version.

1. Select the **HTTP trigger** function template, or select **Skip for now** to create a project without a function. You can always [add a function to your project](#add-a-function-to-your-project) later.

   > **Tip**
   > To view additional templates, select the **Change template filter** option and set the value to **Core** or **All**.

1. For the function name, enter **HttpExample**, select Enter, then select **Function** authorization.

   This authorization level requires that you provide a [function key](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>) when you call the function endpoint.

1. From the dropdown list, select **Add to workspace**.

1. In the **Do you trust the authors of the files in this folder?** window, select **Yes**.

Visual Studio Code creates a function in your chosen language and in the template for an HTTP-triggered function.

### Generated project files

The project template creates a project in your chosen language and installs the required dependencies. For any language, the new project has these files:

* **host.json**: Lets you configure the Functions host. These settings apply when you're running functions locally and when you're running them in Azure. For more information, see [host.json reference](<../../11_Reference/functions_host_json/_index.md>).

* **local.settings.json**: Maintains settings used when you're locally running functions. These settings are used only when you're running functions locally. For more information, see [Local settings file](#local-settings).

  > **Important**
  > Because the **local.settings.json** file can contain secrets, make sure to exclude the file from your project source control.

* **Dockerfile** (optional): Lets you create a containerized function app from your project by using an approved base image for your project. You only get this file when you run the command `Azure Functions: Create New Containerized Project...`. You can add a Dockerfile to an existing project by using the `func init --docker-only` command in [Core Tools](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>).  

An HttpExample.cs class library file, the contents of which vary depending on whether your project runs in an [isolated worker process](<../dotnet_isolated_process_guide/03_Project_structure.md#project-structure>) or [in-process](<../functions_dotnet_class_library/02_Functions_class_library_project.md#functions-class-library-project>) with the Functions host.

These files are created:
 
+ A pom.xml file in the root folder that defines the project and deployment parameters, including project dependencies and the [Java version](<../functions_reference_java/04_Java_versions.md#java-versions>). The pom.xml also contains information about the Azure resources that are created during a deployment.

+ A [Functions.java file](<../functions_reference_java/03_Triggers_and_annotations.md#triggers-and-annotations>) in your src path that implements the function.
Files generated depend on the chosen Node.js programming model for Functions:

**v4**

+ A package.json file in the root folder.

+ A named .js file in the _src\functions_ folder, which contains both the function definition and your function code.

**v3**
+ A package.json file in the root folder.

+  An HttpExample folder that contains: 

    + The [function.json definition file](<../functions_reference_node/02_Building_your_function_app.md#folder-structure>)
    + An [index.js file](<../functions_reference_node/01_Programming_model.md#programming-model>), which contains the function code.

---

An HttpExample folder is created that contains:

+ The [function.json definition file](<../functions_reference_powershell/01_Folder_structure.md#folder-structure>)
+ A run.ps1 file, which contains the function code.

Files generated depend on the chosen Python programming model for Functions:
 
**v2**

+ A project-level requirements.txt file that lists packages required by Functions.

+ A function_app.py file that contains both the function definition and code.

**v1**

+ A project-level requirements.txt file that lists packages required by Functions.

+ An HttpExample folder that contains:
    + The [function.json definition file](<../functions_reference_python/_index.md>)
    + An \_\_init\_\_.py file, which contains the function code.

---

At this point, you can [run your HTTP trigger function locally](#run-functions-locally).
