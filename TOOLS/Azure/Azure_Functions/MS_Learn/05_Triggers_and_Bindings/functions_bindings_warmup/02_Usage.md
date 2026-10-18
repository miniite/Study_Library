---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_warmup/02_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions warmup trigger - Usage

[← Install extension + Example](<01_Install_extension_Example.md>) · [overview ↑](<_index.md>) · section 2/2 of [Azure Functions warmup trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Understand how to use the warmup trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following considerations apply to using a warmup function in C#:

**Isolated worker model**

- Your function must be named `warmup` (case-insensitive) using the `Function` attribute.
- A return value attribute isn't required.
- Use the `Microsoft.Azure.Functions.Worker.Extensions.Warmup` package
- You can pass an object instance to the function.

**In-process model**

- Your function must be named `warmup` (case-insensitive) using the `FunctionName` attribute.
- A return value attribute isn't required.
- You must be using version `3.0.5` of the `Microsoft.Azure.WebJobs.Extensions` package, or a later version. 
- You can pass a `WarmupContext` instance to the function.

---

Your function must be named `warmup` (case-insensitive) using the `FunctionName` annotation. 
**Model v4**
See the list of considerations at the top of the page for general usage advice.
**Model v3**
The function type in _function.json_ must be set to `warmupTrigger`.
The function type in function.json must be set to `warmupTrigger`.

## Next steps

+ [Learn more about Azure functions triggers and bindings](<../functions_triggers_bindings/_index.md>)
+ [Learn more about Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>)
