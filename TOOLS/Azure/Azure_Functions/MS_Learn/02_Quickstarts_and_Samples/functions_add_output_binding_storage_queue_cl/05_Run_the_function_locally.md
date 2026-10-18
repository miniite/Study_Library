---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_cl/05_Run_the_function_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using command line tools - Run the function locally

[← Update the tests](<04_Update_the_tests.md>) · [View the message in the Azure Storage queue →](<06_View_the_message_in_the_Azure_Stor.md>) · section 5/7 of [Connect Azure Functions to Azure Storage using command line tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to connect Azure Functions to an Azure Storage queue by adding an output binding to your command line project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Run your function by starting the local Azure Functions runtime host from the *LocalFunctionProj* folder.

    ```console
    func start
    ```

    Toward the end of the output, the following lines must appear:

    ![Screenshot of terminal window output when running function locally.](<../../_media/functions_test_local_terminal_03fccf.png>)
    
    >**Note**
    > If HttpExample doesn't appear as shown above, you likely started the host from outside the root folder of the project. In that case, use **Ctrl**+**C** to stop the host, go to the project's root folder, and run the previous command again.

1. Copy the URL of your HTTP function from this output to a browser and append the query string `?name=<YOUR_NAME>`, making the full URL like `http://localhost:7071/api/HttpExample?name=Functions`. The browser should display a response message that echoes back your query string value. The terminal in which you started your project also shows log output as you make requests.

1. When you're done, press <kbd>Ctrl + C</kbd> and type `y` to stop the functions host.
