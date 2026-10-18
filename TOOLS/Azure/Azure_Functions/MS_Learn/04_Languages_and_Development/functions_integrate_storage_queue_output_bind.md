---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_integrate_storage_queue_output_bind"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-integrate-storage-queue-output-binding"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add messages to an Azure Storage queue using Functions

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-integrate-storage-queue-output-binding)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Azure Functions to create a serverless function that's triggered by an HTTP request and creates a message in an Azure Storage queue.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-integrate-storage-queue-output-binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-integrate-storage-queue-output-binding); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, input and output bindings provide a declarative way to make data from external services available to your code. In this article, you use an output binding to create a message in a queue when an HTTP request triggers a function. You use Azure storage container to view the queue messages that your function creates.

## Prerequisites

- An Azure subscription. If you don't have one, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

- Follow the directions in [Create your first function in the Azure portal](<functions_create_function_app_portal/_index.md>), omitting the **Clean up resources** step, to create the function app and function to use in this article.

## Add an output binding

In this section, you use the portal UI to add an Azure Queue Storage output binding to the function you created in the prerequisites. This binding makes it possible to write minimal code to create a message in a queue. You don't need to write code for such tasks as opening a storage connection, creating a queue, or getting a reference to a queue. The Azure Functions runtime and queue output binding take care of those tasks for you.

1. In the Azure portal, search for and select the function app that you created in [Create your first function from the Azure portal](<../01_Overview_and_Resources/functions_get_started.md>).

1. In your function app, select the function that you created.

1. Select **Integration**, and then select **+ Add output**.

   ![Screenshot that shows how to create an output binding for your function.](<../_media/function_create_output_binding_45de36.png>)

1. Select the **Azure Queue Storage** binding type and add the settings as specified in the table that follows this screenshot:

    ![Screenshot that shows how to add a Queue Storage output binding to a function in the Azure portal.](<../_media/function_create_output_binding_details_e2c67c.png>)

    | Setting      |  Suggested value   | description                              |
    | ------------ |  ------- | -------------------------------------------------- |
    | **Message parameter name** | outputQueueItem | The name of the output binding parameter. |
    | **Queue name**   | outqueue  | The name of the queue to connect to in your storage account. |
    | **Storage account connection** | AzureWebJobsStorage | You can use the existing storage account connection used by your function app or create a new one.  |

1. Select **OK** to add the binding.

Now that you have an output binding defined, you need to update the code to use the binding to add messages to a queue.  

## Add code that uses the output binding

In this section, you add code that writes a message to the output queue. The message includes the value passed to the HTTP trigger in the query string. For example, if the query string includes `name=Azure`, the queue message is *Name passed to the function: Azure*.

1. In your function, select **Code + Test** to display the function code in the editor.

1. Update the function code, according to your function language:

    # [C\#](#tab/csharp)

    Add an **outputQueueItem** parameter to the method signature as shown in the following example:

    ```cs
    public static async Task<IActionResult> Run(HttpRequest req,
        ICollector<string> outputQueueItem, ILogger log)
    {
        ...
    }
    ```

    In the body of the function, just before the `return` statement, add code that uses the parameter to create a queue message:

    ```cs
    outputQueueItem.Add("Name passed to the function: " + name);
    ```

    # [JavaScript](#tab/nodejs)

    To create a queue message, add code that uses the output binding on the `context.bindings` object:

    ```javascript
    context.bindings.outputQueueItem = "Name passed to the function: " + 
                (req.query.name || req.body.name);
    ```

    ---

1. Select **Save** to save your changes.

## Test the function

1. After the code changes are saved, select **Test**.

1. Confirm that your test matches this screenshot, and then select **Run**.

    ![Screenshot that shows how to test the Queue Storage binding in the Azure portal.](<../_media/functions_test_run_function_f05dce.png>)

    Notice that the **Request body** contains the `name` value *Azure*. This value appears in the queue message created when the function is invoked.

    As an alternative to selecting **Run**, you can call the function by entering a URL in a browser and specifying the `name` value in the query string. This browser method is shown in [Create your first function from the Azure portal](<../01_Overview_and_Resources/functions_get_started.md>).

1. Check the logs to make sure that the function succeeded.

   A new queue named **outqueue** is created in your storage account by the Functions runtime when the output binding is first used. You use storage account to verify that the queue and a message in it were created.

### Find the storage account connected to AzureWebJobsStorage

1. In your function app, expand **Settings**, and then select **Environment variables**.

1. In the **App settings** tab, select **AzureWebJobsStorage**.

    ![Screenshot that shows the Configuration page with AzureWebJobsStorage selected.](<../_media/function_find_storage_account_173629.png>)

1. Locate and make note of the account name.

    ![Screenshot that shows how to locate the storage account connected to AzureWebJobsStorage.](<../_media/function_storage_account_name_30db15.png>)

### Examine the output queue

1. In the resource group for your function app, select the storage account that you're using.

1. Under **Queue service**, select **Queues**, and select the queue named **outqueue**.

   The queue contains the message that the queue output binding created when you ran the HTTP-triggered function. If you invoked the function with the default `name` value of *Azure*, the queue message is *Name passed to the function: Azure*.

1. Run the function again.

   A new message appears in the queue.  

## Clean up resources

In the preceding steps, you created Azure resources in a resource group. If you don't expect to need these resources in the future, you can delete them by deleting the resource group:

1. From the Azure portal menu or home page, select **Resource groups** > **myResourceGroup**.

1. On the **myResourceGroup** pane, make sure that the listed resources are the ones you want to delete.

1. Select **Delete resource group**. Type **myResourceGroup** in the text box to confirm, and then select **Delete**.

## Related content

In this article, you added an output binding to an existing function. For more information about binding to Queue Storage, see [Queue Storage trigger and bindings](<../05_Triggers_and_Bindings/functions_bindings_storage_queue/_index.md>).

* [Azure Functions triggers and bindings concepts](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-triggers-bindings)  
  Learn how Functions integrates with other services.  
* [Azure Functions developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference)  
  Provides more technical information about the Functions runtime and a reference for coding functions and defining triggers and bindings.
* [Code and test Azure Functions locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local)  
  Describes the options for developing your functions locally.
