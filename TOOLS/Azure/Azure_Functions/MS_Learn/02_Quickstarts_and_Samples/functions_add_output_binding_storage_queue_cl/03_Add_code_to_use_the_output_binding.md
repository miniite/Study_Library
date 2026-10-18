---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_cl/03_Add_code_to_use_the_output_binding"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using command line tools - Add code to use the output binding

[← Add an output binding definition to the function](<02_Add_an_output_binding_definition_t.md>) · [Update the tests →](<04_Update_the_tests.md>) · section 3/7 of [Connect Azure Functions to Azure Storage using command line tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to connect Azure Functions to an Azure Storage queue by adding an output binding to your command line project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With the queue binding defined, you can now update your function to receive the `msg` output parameter and write messages to the queue.

Update your function to write messages directly to the queue by using the Azure Queue Storage SDK.

Update *HttpExample\\function_app.py* to match the following code, add the `msg` parameter to the function definition and `msg.set(name)` under the `if name:` statement:

The `msg` parameter is an instance of the [`azure.functions.Out class`](https://learn.microsoft.com/en-us/python/api/azure-functions/azure.functions.out). The `set` method writes a string message to the queue. In this case, it's the `name` passed to the function in the URL query string.

Add code that uses the output binding object on `context.extraOutputs` to create a queue message. Add this code before the return statement.

At this point, your function could look as follows:

Add code that uses the output binding object on `context.extraOutputs` to create a queue message. Add this code before the return statement.

At this point, your function could look as follows:

Add code that uses the `Push-OutputBinding` cmdlet to write text to the queue using the `msg` output binding. Add this code before you set the OK status in the `if` statement.

At this point, your function must look as follows:  

**Isolated worker model**

Replace the existing `Run` method with the following code:

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Add code that uses the `msg` output binding object to create a queue message. Add this code before the method returns.

At this point, your function must look as follows:

---

Now, you can use the new `msg` parameter to write to the output binding from your function code. Add the following line of code before the success response to add the value of `name` to the `msg` output binding.

When you use an output binding, you don't have to use the Azure Storage SDK code for authentication, getting a queue reference, or writing data. The Functions runtime and queue output binding do those tasks for you.

Your `run` method must now look like the following example:
