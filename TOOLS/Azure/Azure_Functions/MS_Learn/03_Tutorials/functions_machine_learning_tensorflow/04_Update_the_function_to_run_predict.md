---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_machine_learning_tensorflow/04_Update_the_function_to_run_predict"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow - Update the function to run predictions

[← Import the TensorFlow model and add helper code](<03_Import_the_TensorFlow_model_and_ad.md>) · [Next steps →](<05_Next_steps.md>) · section 4/5 of [Tutorial: Apply machine learning models in Azure Functions with Python and TensorFlow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use Python, TensorFlow, and Azure Functions with a machine learning model to classify an image based on its contents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow](https://learn.microsoft.com/en-us/azure/azure-functions/functions-machine-learning-tensorflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Open *classify/\_\_init\_\_.py* in a text editor and add the following lines after the existing `import` statements to import the standard JSON library and the *predict* helpers:

    :::code language="python" source="~/functions-python-tensorflow-tutorial/end/classify/__init__.py" range="1-6" highlight="5-6":::

1. Replace the entire contents of the `main` function with the following code:

    :::code language="python" source="~/functions-python-tensorflow-tutorial/end/classify/__init__.py" range="8-19":::

    This function receives an image URL in a query string parameter named `img`. It then calls `predict_image_from_url` from the helper library to download and classify the image using the TensorFlow model. The function then returns an HTTP response with the results. 

    > **Important**
    > Because this HTTP endpoint is called by a web page hosted on another domain, the response includes an `Access-Control-Allow-Origin` header to satisfy the browser's Cross-Origin Resource Sharing (CORS) requirements.
    >
    > In a production application, change `*` to the web page's specific origin for added security.

1. Save your changes, then assuming that dependencies have finished installing, start the local function host again with `func start`. Be sure to run the host in the *start* folder with the virtual environment activated. Otherwise the host will start, but you will see errors when invoking the function.

    ```
    func start
    ```

1. In a browser, open the following URL to invoke the function with the URL of a cat image and confirm that the returned JSON classifies the image as a cat.

    ```
    http://localhost:7071/api/classify?img=https://raw.githubusercontent.com/Azure-Samples/functions-python-tensorflow-tutorial/master/resources/assets/samples/cat1.png
    ```
    
1. Keep the host running because you use it in the next step. 

### Run the local web app front end to test the function

To test invoking the function endpoint from another web app, there's a simple app in the repository's *frontend* folder.

1. Open a new terminal or command prompt and activate the virtual environment (as described earlier under [Create and activate a Python virtual environment](#create-and-activate-a-python-virtual-environment)).

1. Navigate to the repository's *frontend* folder.

1. Start an HTTP server with Python:

    # [bash](#tab/bash)

    ```bash 
    python -m http.server
    ```
    
    # [PowerShell](#tab/powershell)

    ```powershell
    py -m http.server
    ```

    # [Cmd](#tab/cmd)

    ```cmd
    py -m http.server
    ```

1. In a browser, navigate to `localhost:8000`, then enter one of the following photo URLs into the textbox, or use the URL of any publicly accessible image.

    - `https://raw.githubusercontent.com/Azure-Samples/functions-python-tensorflow-tutorial/master/resources/assets/samples/cat1.png`
    - `https://raw.githubusercontent.com/Azure-Samples/functions-python-tensorflow-tutorial/master/resources/assets/samples/cat2.png`
    - `https://raw.githubusercontent.com/Azure-Samples/functions-python-tensorflow-tutorial/master/resources/assets/samples/dog1.png`
    - `https://raw.githubusercontent.com/Azure-Samples/functions-python-tensorflow-tutorial/master/resources/assets/samples/dog2.png`
    
1. Select **Submit** to invoke the function endpoint to classify the image.

    ![Screenshot of finished project](<../../_media/functions_machine_learning_tensorflow_sc_62b152.png>)

    If the browser reports an error when you submit the image URL, check the terminal in which you're running the function app. If you see an error like "No module found 'PIL'", you may have started the function app in the *start* folder without first activating the virtual environment you created earlier. If you still see errors, run `pip install -r requirements.txt` again with the virtual environment activated and look for errors.

> **Note**
> The model always classifies the content of the image as a cat or a dog, regardless of whether the image contains either, defaulting to dog. Images of tigers and panthers, for example, typically classify as cat, but images of elephants, carrots, or airplanes classify as dog.

## Clean up resources

Because the entirety of this tutorial runs locally on your machine, there are no Azure resources or services to clean up.
