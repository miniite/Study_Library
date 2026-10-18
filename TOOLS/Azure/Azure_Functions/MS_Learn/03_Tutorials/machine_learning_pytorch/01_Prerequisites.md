---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/machine_learning_pytorch/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Deploy a pre-trained image classification model to Azure Functions with PyTorch - Prerequisites

[← overview](<_index.md>) · [Create a local functions project →](<02_Create_a_local_functions_project.md>) · section 1/4 of [Tutorial: Deploy a pre-trained image classification model to Azure Functions with PyTorch](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use a pre-trained ResNet 18 deep neural network from PyTorch with Azure Functions to assign 1 of 1000 ImageNet labels to an image.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch](https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- [Python 3.7.4 or above](https://www.python.org/downloads/release/python-374/). (Python 3.8.x and Python 3.6.x are also verified with Azure Functions.)
- The [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>)
- A code editor such as [Visual Studio Code](https://code.visualstudio.com/)

### Prerequisite check

1. In a terminal or command window, run `func --version` to check that the Azure Functions Core Tools are version 2.7.1846 or later.
1. Run `python --version` (Linux/macOS) or `py --version` (Windows) to check your Python version reports 3.7.x.

## Clone the tutorial repository

1. In a terminal or command window, clone the following repository using Git:

    ```
    git clone https://github.com/Azure-Samples/functions-python-pytorch-tutorial.git
    ```

1. Navigate into the folder and examine its contents.

    ```
    cd functions-python-pytorch-tutorial
    ```

    - *start* is your working folder for the tutorial.
    - *end* is the final result and full implementation for your reference.
    - *resources* contains the machine learning model and helper libraries.
    - *frontend* is a website that calls the function app.

## Create and activate a Python virtual environment

Navigate to the *start* folder and run the following commands to create and activate a virtual environment named `.venv`.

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
py -m venv .venv
.venv\scripts\activate
```

**Cmd**

```cmd
cd start
py -m venv .venv
.venv\scripts\activate
```

---

You run all subsequent commands in this activated virtual environment. (To exit the virtual environment, run `deactivate`.)
