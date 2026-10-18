---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/develop_python_worker_extensions/02_Consume_your_extension_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Python worker extensions for Azure Functions - Consume your extension locally

[← Prerequisites + Create the Python Worker extension](<01_Prerequisites_Create_the_Python_Wo.md>) · [Publish your extension →](<03_Publish_your_extension.md>) · section 2/3 of [Develop Python worker extensions for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to create and publish worker extensions that let you inject middleware behavior into Python functions running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions](https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now that you've created an extension, you can use it in an app project to verify it works as intended. 

### Create an HTTP trigger function

1. Create a new folder for your app project and navigate to it. 

1. From the appropriate shell, such as Bash, run the following command to initialize the project:

    ```bash
    func init --python
    ```

1. Use the following command to create a new HTTP trigger function that allows anonymous access:

    ```bash
    func new -t HttpTrigger -n HttpTrigger -a anonymous
    ```

### Activate a virtual environment

1. Create a Python virtual environment, based on OS as follows:

    # [Linux](#tab/linux)
    ```bash
    python3 -m venv .venv
    ```
    # [Windows](#tab/windows)
    ```console
    py -m venv .venv
    ``` 
    ---

1. Activate the Python virtual environment, based on OS as follows:
    # [Linux](#tab/linux)
    ```bash
    source .venv/bin/activate
    ```
    # [Windows](#tab/windows)
    ```console
    .venv\Scripts\Activate.ps1
    ``` 
    ---

### Configure the extension

1. Install remote packages for your function app project using the following command: 
    
    ```bash
    pip install -r requirements.txt
    ```

1. Install the extension from your local file path, in editable mode as follows:

    ```bash
    pip install -e <PYTHON_WORKER_EXTENSION_ROOT>
    ```

    In this example, replace `<PYTHON_WORKER_EXTENSION_ROOT>` with the root file location of your extension project.

    When a customer uses your extension, they'll instead add your extension package location to the requirements.txt file, as in the following examples:

    # [PyPI](#tab/pypi)
    ```python
    # requirements.txt
    python_worker_extension_timer==1.0.0
    ``` 
    # [GitHub](#tab/github)
    
    ```python
    # requirements.txt
    git+https://github.com/Azure-Samples/python-worker-extension-timer@main
    ```
    ---

1. Open the local.settings.json project file and add the following field to `Values`:

    ```json
    "PYTHON_ENABLE_WORKER_EXTENSIONS": "1" 
    ```

    When running in Azure, you instead add `PYTHON_ENABLE_WORKER_EXTENSIONS=1` to the [app settings in the function app](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>).

1. Add following two lines before the `main` function in *\_\_init.py\_\_* file for the v1 programming model, or in the *function_app.py* file for the v2 programming model:

    ```python
    from python_worker_extension_timer import TimerExtension
    TimerExtension.configure(append_to_http_response=True)
    ```

    This code imports the `TimerExtension` module and sets the `append_to_http_response` configuration value.

### Verify the extension

1. From your app project root folder, start the function host using `func host start --verbose`. You should see the local endpoint of your function in the output as `https://localhost:7071/api/HttpTrigger`.

1. In the browser, send a GET request to `https://localhost:7071/api/HttpTrigger`. You should see a response like the following, with the **TimeElapsed** data for the request appended. 

    ```
    This HTTP triggered function executed successfully. Pass a name in the query string or in the request body for a personalized response. (TimeElapsed: 0.0009996891021728516 sec)
    ```
