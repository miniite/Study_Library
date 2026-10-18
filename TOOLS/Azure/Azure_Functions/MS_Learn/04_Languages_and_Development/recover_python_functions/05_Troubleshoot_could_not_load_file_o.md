---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/recover_python_functions/05_Troubleshoot_could_not_load_file_o"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Python errors in Azure Functions - Troubleshoot: could not load file or assembly

[← Troubleshoot: python exited with code 139](<04_Troubleshoot_python_exited_with_co.md>) · [Troubleshoot: unable to resolve the Azure Storage connection →](<06_Troubleshoot_unable_to_resolve_the.md>) · section 5/8 of [Troubleshoot Python errors in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to troubleshoot Python functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions](https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can see this error when you're running locally using the v2 programming model. This error is caused by a known issue to be resolved in an upcoming release.

This is an example message for this error:

>DurableTask.Netherite.AzureFunctions: Could not load file or assembly 'Microsoft.Azure.WebJobs.Extensions.DurableTask, Version=2.0.0.0, Culture=neutral, PublicKeyToken=014045d636e89289'.  
>The system cannot find the file specified.

The error occurs because of an issue with how the extension bundle was cached. To troubleshoot the issue, run this command with `--verbose` to see more details: 

```console
func host start --verbose
```

It's likely you're seeing this caching issue when you see an extension loading log like `Loading startup extension <>` that isn't followed by `Loaded extension <>`. 

To resolve this issue: 

1. Find the `.azure-functions-core-tools` path by running: 

    ```console 
    func GetExtensionBundlePath
    ```

1. Delete the `.azure-functions-core-tools` directory.

    ### [Bash](#tab/bash)
    
    ```bash
    rm -r <insert path>/.azure-functions-core-tools
    ```
    
    ### [PowerShell](#tab/powershell)
    
    ```powershell
    Remove-Item <insert path>/.azure-functions-core-tools
    ```
    
    ### [Cmd](#tab/cmd)
    
    ```cmd
    rmdir <insert path>/.azure-functions-core-tools
    ```
    
    ---

The cache directory is recreated when you run Core Tools again.
