---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_input_secret/04_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Secret input binding for Azure Functions - Usage

[← Configuration](<03_Configuration.md>) · [overview ↑](<_index.md>) · section 4/4 of [Dapr Secret input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to access Dapr Secret input binding data during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use the Dapr secret input binding, start by setting up a Dapr secret store component. You can learn more about which component to use and how to set it up in the official Dapr documentation.

- [Dapr secret store component specs](https://docs.dapr.io/reference/components-reference/supported-secret-stores/)
- [How to: Retrieve a secret](https://docs.dapr.io/developing-applications/building-blocks/secrets/howto-secrets/)

**Python v2**

To use the `daprSecret` in **Python v2**, set up your project with the correct dependencies.

1. [Create and activate a virtual environment](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>). 

1. In your `requirements.text` file, add the following line:

   ```txt
   azure-functions==1.18.0b3
   ```

1. In the terminal, install the Python library.

   ```bash
   pip install -r .\requirements.txt
   ```

1. Modify your `local.setting.json` file with the following configuration:

   ```json
   "PYTHON_ISOLATE_WORKER_DEPENDENCIES":1
   ```

**Python v1**

The Python v1 model requires no additional changes, aside from setting up the secret store.  

---

## Next steps

[Learn more about Dapr secrets.](https://docs.dapr.io/developing-applications/building-blocks/secrets/)
