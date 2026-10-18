---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_debug_powershell_local/01_Example_function_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug PowerShell Azure Functions locally - Example function app

[← overview](<_index.md>) · [Debug in Visual Studio Code →](<02_Debug_in_Visual_Studio_Code.md>) · section 1/4 of [Debug PowerShell Azure Functions locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to debug PowerShell functions when running locally.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The function app used in this article has a single HTTP triggered function and has the following files:

```
PSFunctionApp
 | - HttpTriggerFunction
 | | - run.ps1
 | | - function.json
 | - local.settings.json
 | - host.json
 | - profile.ps1
```

This function app is similar to the one you get when you complete the [PowerShell quickstart](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>).

The function code in `run.ps1` looks like the following script:

```powershell
param($Request)

$name = $Request.Query.Name

if($name) {
    $status = 200
    $body = "Hello $name"
}
else {
    $status = 400
    $body = "Please pass a name on the query string or in the request body."
}

Push-OutputBinding -Name Response -Value ([HttpResponseContext]@{
    StatusCode = $status
    Body = $body
})
```

## Set the attach point

To debug any PowerShell function, the function needs to stop for the debugger to be attached. The `Wait-Debugger` cmdlet stops execution and waits for the debugger.

>**Note**
>When using PowerShell 7, you don't need to add the `Wait-Debugger` call in your code.

All you need to do is add a call to the `Wait-Debugger` cmdlet just above the `if` statement, as follows:

```powershell
param($Request)

$name = $Request.Query.Name

# This is where we will wait for the debugger to attach
Wait-Debugger

if($name) {
    $status = 200
    $body = "Hello $name"
}
# ...
```

Debugging starts at the `if` statement. 

With `Wait-Debugger` in place, you can now debug the functions using either Visual Studio Code or a PowerShell console.
