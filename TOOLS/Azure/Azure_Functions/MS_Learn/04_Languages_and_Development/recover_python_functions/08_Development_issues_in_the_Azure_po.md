---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/recover_python_functions/08_Development_issues_in_the_Azure_po"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Python errors in Azure Functions - Development issues in the Azure portal

[← Functions not found after deployment](<07_Functions_not_found_after_deployme.md>) · [overview ↑](<_index.md>) · section 8/8 of [Troubleshoot Python errors in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to troubleshoot Python functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions](https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When using the [Azure portal](https://portal.azure.com/), take into account these known issues and their workarounds:

* There are general limitations for writing your function code in the portal. For more information, see [Development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>). 
* To delete a function from a function app in the portal, remove the function code from the file itself. The **Delete** button doesn't work to remove the function when using the Python v2 programming model.
* When creating a function in the portal, you might be admonished to use a different tool for development. There are several scenarios where you can't edit your code in the portal, including when a syntax error has been detected. In these scenarios, use [Visual Studio Code](<../functions_develop_vs_code/_index.md>) or [Azure Functions Core Tools](<../functions_run_local/_index.md>) to develop and publish your function code.

## Next steps

If you're unable to resolve your issue, contact the Azure Functions team:

> [!div class="nextstepaction"]
> [Report an unresolved issue](https://github.com/Azure/azure-functions-python-worker/issues)
