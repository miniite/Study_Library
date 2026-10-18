---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_machine_learning_tensorflow/02_Create_a_local_functions_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow - Create a local functions project

[← Prerequisites](<01_Prerequisites.md>) · [Import the TensorFlow model and add helper code →](<03_Import_the_TensorFlow_model_and_ad.md>) · section 2/5 of [Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use Python, TensorFlow, and Azure Functions with a machine learning model to classify an image based on its contents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow](https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, a function project is a container for one or more individual functions that each responds to a specific trigger. All functions in a project share the same local and hosting configurations. In this section, you create a function project that contains a single boilerplate function named `classify` that provides an HTTP endpoint. You add more specific code in a later section.

1. In the *start* folder, use the Azure Functions Core Tools to initialize a Python function app:

    ```
    func init --worker-runtime python
    ```

    After initialization, the *start* folder contains various files for the project, including configurations files named [local.settings.json](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>) and [host.json](<../../11_Reference/functions_host_json/_index.md>). Because *local.settings.json* can contain secrets downloaded from Azure, the file is excluded from source control by default in the *.gitignore* file.

    > **Tip**
    > Because a function project is tied to a specific runtime, all the functions in the project must be written with the same language.

1. Add a function to your project by using the following command, where the `--name` argument is the unique name of your function and the `--template` argument specifies the function's trigger. `func new` create a subfolder matching the function name that contains a code file appropriate to the project's chosen language and a configuration file named *function.json*.

    ```
    func new --name classify --template "HTTP trigger"
    ```

    This command creates a folder matching the name of the function, *classify*. In that folder are two files: *\_\_init\_\_.py*, which contains the function code, and *function.json*, which describes the function's trigger and its input and output bindings. For details on the contents of these files, see [Programming model](<../../04_Languages_and_Development/functions_reference_python/_index.md>) in the Python developer guide.

## Run the function locally

1. Start the function by starting the local Azure Functions runtime host in the *start* folder:

    ```
    func start
    ```
    
1. Once you see the `classify` endpoint appear in the output, navigate to the URL, ```http://localhost:7071/api/classify?name=Azure```. The message "Hello Azure!" should appear in the output.

1. Use **Ctrl**-**C** to stop the host.
