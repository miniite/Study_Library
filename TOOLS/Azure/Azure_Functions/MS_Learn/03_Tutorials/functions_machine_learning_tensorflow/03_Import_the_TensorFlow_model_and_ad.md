---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_machine_learning_tensorflow/03_Import_the_TensorFlow_model_and_ad"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow - Import the TensorFlow model and add helper code

[← Create a local functions project](<02_Create_a_local_functions_project.md>) · [Update the function to run predictions →](<04_Update_the_function_to_run_predict.md>) · section 3/5 of [Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use Python, TensorFlow, and Azure Functions with a machine learning model to classify an image based on its contents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow](https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To modify the `classify` function to classify an image based on its contents, you use a pre-built TensorFlow model that was trained with and exported from Azure Custom Vision Service. The model, which is contained in the *resources* folder of the sample you cloned earlier, classifies an image based on whether it contains a dog or a cat. You then add some helper code and dependencies to your project.

To build your own model using the free tier of the Custom Vision Service, follow the instructions in the [sample project repository](https://github.com/Azure-Samples/functions-python-tensorflow-tutorial/blob/master/train-custom-vision-model.md).

> **Tip**
> If you want to host your TensorFlow model independent of the function app, you can instead mount a file share containing your model to your Linux function app. To learn more, see [Mount file shares](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/08_Mount_file_shares.md#mount-file-shares>).

1. In the *start* folder, run following command to copy the model files into the *classify* folder. Be sure to include `\*` in the command. 

    # [bash](#tab/bash)
    
    ```bash
    cp ../resources/model/* classify
    ```
    
    # [PowerShell](#tab/powershell)
    
    ```powershell
    copy ..\resources\model\* classify
    ```
    
    # [Cmd](#tab/cmd)
    
    ```cmd
    copy ..\resources\model\* classify
    ```
    
    ---
    
1. Verify that the *classify* folder contains files named *model.pb* and *labels.txt*. If not, check that you ran the command in the *start* folder.

1. In the *start* folder, run the following command to copy a file with helper code into the *classify* folder:

    # [bash](#tab/bash)
    
    ```bash
    cp ../resources/predict.py classify
    ```
    
    # [PowerShell](#tab/powershell)
    
    ```powershell
    copy ..\resources\predict.py classify
    ```
    
    # [Cmd](#tab/cmd)
    
    ```cmd
    copy ..\resources\predict.py classify
    ```
    
    ---

1. Verify that the *classify* folder now contains a file named *predict.py*.

1. Open *start/requirements.txt* in a text editor and add the following dependencies required by the helper code:

    ```txt
    tensorflow==1.14
    Pillow
    requests
    ```
    
1. Save *requirements.txt*.

1. Install the dependencies by running the following command in the *start* folder. Installation may take a few minutes, during which time you can proceed with modifying the function in the next section.

    ```
    pip install --no-cache-dir -r requirements.txt
    ```
    
    On Windows, you may encounter the error, "Could not install packages due to an EnvironmentError: [Errno 2] No such file or directory:" followed by a long pathname to a file like *sharded_mutable_dense_hashtable.cpython-37.pyc*. Typically, this error happens because the depth of the folder path becomes too long. In this case, set the registry key `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem@LongPathsEnabled` to `1` to enable long paths. Alternately, check where your Python interpreter is installed. If that location has a long path, try reinstalling in a folder with a shorter path.

> **Tip**
> When calling upon *predict.py* to make its first prediction, a function named `_initialize` loads the TensorFlow model from disk and caches it in global variables. This caching speeds up subsequent predictions.
