---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_debug_powershell_local/02_Debug_in_Visual_Studio_Code"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug PowerShell Azure Functions locally - Debug in Visual Studio Code

[← Example function app](<01_Example_function_app.md>) · [Debugging in a PowerShell Console →](<03_Debugging_in_a_PowerShell_Console.md>) · section 2/4 of [Debug PowerShell Azure Functions locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to debug PowerShell functions when running locally.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To debug your PowerShell functions in Visual Studio Code, you must have the following installed:

* [PowerShell extension for Visual Studio Code](https://learn.microsoft.com/en-us/powershell/scripting/components/vscode/using-vscode)
* [Azure Functions extension for Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
* [PowerShell Core 6.2 or higher](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows)

After installing these dependencies, load an existing PowerShell Functions project, or [create your first PowerShell Functions project](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>).

>**Note**
> Should your project not have the needed configuration files, you are prompted to add them.

### Set the PowerShell version

PowerShell Core installs side by side with Windows PowerShell. Set PowerShell Core as the PowerShell version to use with the PowerShell extension for Visual Studio Code.

1. Press F1 to display the command pallet, then search for `Session`.

1. Choose **PowerShell: Show Session Menu**.

1. If your **Current session** isn't **PowerShell Core 6**, choose **Switch to: PowerShell Core 6**.

When you have a PowerShell file open, you see the version displayed in green at the bottom right of the window. Selecting this text also displays the session menu. To learn more, see the [Choosing a version of PowerShell to use with the extension](https://learn.microsoft.com/en-us/powershell/scripting/components/vscode/using-vscode#choosing-a-version-of-powershell-to-use-with-the-extension).

### Start the function app

Verify that `Wait-Debugger` is set in the function where you want to attach the debugger.  With `Wait-Debugger` added, you can debug your function app using Visual Studio Code.

Choose the **Debug** pane and then **Attach to PowerShell function**.

![debugger](https://user-images.githubusercontent.com/2644648/56166073-8a7b3780-5f89-11e9-85ce-36ed38e221a2.png)

You can also press the F5 key to start debugging.

The start debugging operation does the following tasks:

* Runs `func extensions install` in the terminal to install any Azure Functions extensions required by your function app.
* Runs `func host start` in the terminal to start the function app in the Functions host.
* Attach the PowerShell debugger to the PowerShell runspace within the Functions runtime.

>**Note**
> You need to ensure PSWorkerInProcConcurrencyUpperBound is set to 1 to ensure correct debugging experience in Visual Studio Code. This is the default.

With your function app running, you need a separate PowerShell console to call the HTTP triggered function.

In this case, the PowerShell console is the client. The `Invoke-RestMethod` is used to trigger the function.

In a PowerShell console, run the following command:

```powershell
Invoke-RestMethod "http://localhost:7071/api/HttpTrigger?Name=Functions"
```

You'll notice that a response isn't immediately returned. That's because `Wait-Debugger` has attached the debugger and PowerShell execution went into break mode as soon as it could. This is because of the [BreakAll concept](#breakall-might-cause-your-debugger-to-break-in-an-unexpected-place), which is explained later. After you press the `continue` button, the debugger now breaks on the line right after `Wait-Debugger`.

At this point, the debugger is attached and you can do all the normal debugger operations. For more information on using the debugger in Visual Studio Code, see [the official documentation](https://code.visualstudio.com/Docs/editor/debugging#_debug-actions).

After you continue and fully invoke your script, you'll notice that:

* The PowerShell console that did the `Invoke-RestMethod` has returned a result
* The PowerShell Integrated Console in Visual Studio Code is waiting for a script to be executed

Later when you invoke the same function, the debugger in PowerShell extension breaks right after the `Wait-Debugger`.
