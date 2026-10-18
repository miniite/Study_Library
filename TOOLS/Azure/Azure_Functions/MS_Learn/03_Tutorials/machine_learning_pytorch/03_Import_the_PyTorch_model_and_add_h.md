---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/machine_learning_pytorch/03_Import_the_PyTorch_model_and_add_h"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Deploy a pre-trained image classification model to Azure Functions with PyTorch - Import the PyTorch model and add helper code

[← Create a local functions project](<02_Create_a_local_functions_project.md>) · [Update the function to run predictions →](<04_Update_the_function_to_run_predict.md>) · section 3/4 of [Tutorial: Deploy a pre-trained image classification model to Azure Functions with PyTorch](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use a pre-trained ResNet 18 deep neural network from PyTorch with Azure Functions to assign 1 of 1000 ImageNet labels to an image.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch](https://learn.microsoft.com/en-us/azure/azure-functions/machine-learning-pytorch); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To modify the `classify` function to classify an image based on its contents, you use a pre-trained [ResNet](https://arxiv.org/abs/1512.03385) model. The pre-trained model, which comes from [PyTorch](https://pytorch.org/hub/pytorch_vision_resnet/), classifies an image into 1 of 1000 [ImageNet classes](https://gist.github.com/yrevar/942d3a0ac09ec9e5eb3a). You then add some helper code and dependencies to your project.

1. In the *start* folder, run the following command to copy the prediction code and labels into the *classify* folder.

    # [bash](#tab/bash)

    ```bash
    cp ../resources/predict.py classify
    cp ../resources/labels.txt classify
    ```

    # [PowerShell](#tab/powershell)

    ```powershell
    copy ..\resources\predict.py classify
    copy ..\resources\labels.txt classify
    ```

    # [Cmd](#tab/cmd)

    ```cmd
    copy ..\resources\predict.py classify
    copy ..\resources\labels.txt classify
    ```

    ---

1. Verify that the *classify* folder contains files named *predict.py* and *labels.txt*. If not, check that you ran the command in the *start* folder.

1. Open *start/requirements.txt* in a text editor and add the dependencies required by the helper code, which should look like:

    ```txt
    azure-functions
    requests
    -f https://download.pytorch.org/whl/torch_stable.html
    torch==1.13.0+cpu
    torchvision==0.14.0+cpu
    ```

    > [!Tip]
    > The versions of torch and torchvision must match values listed in the version table of the [PyTorch vision repo](https://github.com/pytorch/vision).

1. Save *requirements.txt*, then run the following command from the *start* folder to install the dependencies.

    ```
    pip install --no-cache-dir -r requirements.txt
    ```

Installation may take a few minutes, during which time you can proceed with modifying the function in the next section.
> **Tip**
> >On Windows, you may encounter the error, "Could not install packages due to an EnvironmentError: [Errno 2] No such file or directory:" followed by a long pathname to a file like *sharded_mutable_dense_hashtable.cpython-37.pyc*. Typically, this error happens because the depth of the folder path becomes too long. In this case, set the registry key `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem@LongPathsEnabled` to `1` to enable long paths. Alternately, check where your Python interpreter is installed. If that location has a long path, try reinstalling in a folder with a shorter path.
