---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/recover_python_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Python errors in Azure Functions

**Learn page, split into 8 sections** · `article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot Python functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions](https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides information to help you troubleshoot errors with your Python functions in Azure Functions. This article supports both the v1 and v2 programming models. Choose the model you want to use from the selector at the top of the article.

> **Note**
> The Python v2 programming model is only supported in the 4.x functions runtime. For more information, see [Azure Functions runtime versions overview](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).

Here are the troubleshooting sections for common issues in Python functions:

* [ModuleNotFoundError and ImportError](#troubleshoot-modulenotfounderror)
* [Cannot import 'cygrpc'](#troubleshoot-cannot-import-cygrpc)
* [Python exited with code 137](#troubleshoot-python-exited-with-code-137)
* [Python exited with code 139](#troubleshoot-python-exited-with-code-139)
* [Sync triggers failed](#sync-triggers-failed)

Specifically with the v2 model, here are some known issues and their workarounds:

* [Could not load file or assembly](#troubleshoot-could-not-load-file-or-assembly)
* [Unable to resolve the Azure Storage connection named Storage](#troubleshoot-unable-to-resolve-the-azure-storage-connection)

General troubleshooting guides for Python Functions include:

* [ModuleNotFoundError and ImportError](#troubleshoot-modulenotfounderror)
* [Cannot import 'cygrpc'](#troubleshoot-cannot-import-cygrpc)
* [Python exited with code 137](#troubleshoot-python-exited-with-code-137)
* [Python exited with code 139](#troubleshoot-python-exited-with-code-139)
* [Sync triggers failed](#sync-triggers-failed)
* [Development issues in the Azure portal](#development-issues-in-the-azure-portal)

## Sections (read in order)

1. [Troubleshoot: ModuleNotFoundError](<01_Troubleshoot_ModuleNotFoundError.md>)
2. [Troubleshoot: cannot import 'cygrpc'](<02_Troubleshoot_cannot_import_cygrpc.md>)
3. [Troubleshoot: python exited with code 137](<03_Troubleshoot_python_exited_with_co.md>)
4. [Troubleshoot: python exited with code 139](<04_Troubleshoot_python_exited_with_co.md>)
5. [Troubleshoot: could not load file or assembly](<05_Troubleshoot_could_not_load_file_o.md>)
6. [Troubleshoot: unable to resolve the Azure Storage connection](<06_Troubleshoot_unable_to_resolve_the.md>)
7. [Functions not found after deployment](<07_Functions_not_found_after_deployme.md>)
8. [Development issues in the Azure portal](<08_Development_issues_in_the_Azure_po.md>)
