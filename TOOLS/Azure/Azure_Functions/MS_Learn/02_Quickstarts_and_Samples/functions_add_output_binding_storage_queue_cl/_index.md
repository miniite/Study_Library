---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_cl"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using command line tools

**Learn page, split into 7 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect Azure Functions to an Azure Storage queue by adding an output binding to your command line project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you integrate an Azure Storage queue with the function and storage account you created in the previous quickstart article. Completing this article incurs no extra costs beyond the few USD cents of the previous quickstart.

Because the Go worker doesn't currently support output bindings, you use the Azure Queue Storage SDK for Go to write data from an HTTP request to a message in the queue.
You achieve this integration by using an *output binding* that writes data from an HTTP request to a message in the queue. To learn more about bindings, see [Azure Functions triggers and bindings concepts](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).

## Sections (read in order)

1. [Configure your local environment](<01_Configure_your_local_environment.md>)
2. [Add an output binding definition to the function](<02_Add_an_output_binding_definition_t.md>)
3. [Add code to use the output binding](<03_Add_code_to_use_the_output_binding.md>)
4. [Update the tests](<04_Update_the_tests.md>)
5. [Run the function locally](<05_Run_the_function_locally.md>)
6. [View the message in the Azure Storage queue](<06_View_the_message_in_the_Azure_Stor.md>)
7. [Next steps](<07_Next_steps.md>)
