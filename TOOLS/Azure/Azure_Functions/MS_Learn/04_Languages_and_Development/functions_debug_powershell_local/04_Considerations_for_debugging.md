---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_debug_powershell_local/04_Considerations_for_debugging"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug PowerShell Azure Functions locally - Considerations for debugging

[← Debugging in a PowerShell Console](<03_Debugging_in_a_PowerShell_Console.md>) · [overview ↑](<_index.md>) · section 4/4 of [Debug PowerShell Azure Functions locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to debug PowerShell functions when running locally.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-debug-powershell-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Keep in mind the following issues when debugging your Functions code.

### `BreakAll` might cause your debugger to break in an unexpected place

The PowerShell extension uses `Debug-Runspace`, which in turn relies on PowerShell's `BreakAll` feature. This feature tells PowerShell to stop at the first command that is executed. This behavior gives you the opportunity to set breakpoints within the debugged runspace.

The Azure Functions runtime runs a few commands before actually invoking your `run.ps1` script, so it's possible that the debugger ends up breaking within the `Microsoft.Azure.Functions.PowerShellWorker.psm1` or `Microsoft.Azure.Functions.PowerShellWorker.psd1`.

Should this break happen,  run the `continue` or `c` command to skip over this breakpoint. You then stop at the expected breakpoint.

## Troubleshooting

If you have difficulties during debugging, you should check for the following:

| Check | Action |
|------|------|
| Run `func --version` from the terminal. If you get an error that `func` can't be found, Core Tools (func.exe) may be missing from the local `path` variable.| [Reinstall Core Tools](<../functions_run_local/_index.md>).|  
| In Visual Studio Code, the default terminal needs to have access to func.exe. Make sure you aren't using a default terminal that doesn't have Core Tools installed, such as Windows Subsystem for Linux (WSL).  | Set the default shell in Visual Studio Code to either PowerShell 7 (recommended) or Windows PowerShell 5.1.|

## Next steps

To learn more about developing Functions using PowerShell, see [Azure Functions PowerShell developer guide](<../functions_reference_powershell/_index.md>).
