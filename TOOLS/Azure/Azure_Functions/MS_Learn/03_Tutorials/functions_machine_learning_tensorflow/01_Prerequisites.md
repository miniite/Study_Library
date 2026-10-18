---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_machine_learning_tensorflow/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow - Prerequisites

[← overview](<_index.md>) · [Create a local functions project →](<02_Create_a_local_functions_project.md>) · section 1/5 of [Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use Python, TensorFlow, and Azure Functions with a machine learning model to classify an image based on its contents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow](https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- [Python 3.7.4](https://www.python.org/downloads/release/python-374/). (Python 3.7.4 and Python 3.6.x are verified with Azure Functions; Python 3.8 and later versions are not yet supported.)
- The [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>)
- A code editor such as [Visual Studio Code](https://code.visualstudio.com/)

### Prerequisite check

1. In a terminal or command window, run `func --version` to check that the Azure Functions Core Tools are version 2.7.1846 or later.
1. Run `python --version` (Linux/macOS) or `py --version` (Windows) to check your Python version reports 3.7.x.

## Clone the tutorial repository

1. In a terminal or command window, clone the following repository using Git:

    ```
    git clone https://github.com/Azure-Samples/functions-python-tensorflow-tutorial.git
    ```

1. Navigate into the folder and examine its contents.

    ```
    cd functions-python-tensorflow-tutorial
    ```

    - *start* is your working folder for the tutorial.
    - *end* is the final result and full implementation for your reference.
    - *resources* contains the machine learning model and helper libraries.
    - *frontend* is a website that calls the function app.

## Create and activate a Python virtual environment

Navigate to the *start* folder and run the following commands to create and activate a virtual environment named `.venv`. Be sure to use Python 3.7, which is supported by Azure Functions.

**bash**

```bash
cd start
python -m venv .venv
source .venv/bin/activate
```

If Python didn't install the venv package on your Linux distribution, run the following command:

```bash
sudo apt-get install python3-venv
```

**PowerShell**

```powershell
cd start
py -3.7 -m venv .venv
.venv\scripts\activate
```

**Cmd**

```cmd
cd start
py -3.7 -m venv .venv
.venv\scripts\activate
```

---

You run all subsequent commands in this activated virtual environment. (To exit the virtual environment, run `deactivate`.)
