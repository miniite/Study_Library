---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/02_Generate_the_Dockerfile"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Generate the Dockerfile

[← Create containerized function apps](<01_Create_containerized_function_apps.md>) · [Create a custom Dockerfile →](<03_Create_a_custom_Dockerfile.md>) · section 2/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions tooling provides a Docker option that generates a Dockerfile with your functions code project. You can use this file with Docker to create your functions in a container that derives from the correct base image, which includes language and version.

The way you create a Dockerfile depends on how you create your project.

**Command line**

- When you create a Functions project using [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>), include the `--docker` option when you run the [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command, as in the following example:

  ```console  
  func init --docker
  ```

- You can also add a Dockerfile to an existing project by using the `--docker-only` option when you run the [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command in an existing project folder, as in the following example:

  ```console
  func init --docker-only
  ```

For a complete example, see [Create a function app in a local Linux container](<../functions_create_container_registry/02_Create_and_test_the_local_function.md#create-and-test-the-local-functions-project>).

**Visual Studio Code**

The Azure Functions extension for Visual Studio Code creates your Dockerfile when it creates your code project. To create a containerized code project:

1. In Visual Studio Code, press **F1** to open the command palette. Search for and run the command `Azure Functions: Create New Containerized Project...`.

1. Select a folder for your new code project, choose **Select**, and follow the remaining prompts.

1. After your project is created, you can open and review the Dockerfile in the root folder you chose for your     project.

**Visual Studio**

- When you create a Functions project, on the **Additional Information** page of the new project dialog box, select the **Enable Docker** option.

- You can always add a Dockerfile to an existing project by using the `--docker-only` option when you run the [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command in an existing project folder, as in the following example:

  ```console
  func init --docker-only
  ```  

---
