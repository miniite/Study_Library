---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/update_language_versions/03_Verify_the_update"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update language stack versions in Azure Functions - Verify the update

[← Update the stack configuration](<02_Update_the_stack_configuration.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Update language stack versions in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Find out how to update the version of the native language used by a function app in Azure Functions, including configurations with multiple slots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions](https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your function app restarts, verify that the language version update was successful.

**Azure portal**

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**.

1. On the **General settings** tab, verify that the language version displays the new version you selected.

1. Select **Overview** on the side menu and confirm that the **Status** shows as **Running**.

**Azure CLI**

Run the [az functionapp show](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-show) command to verify the language version:

---

After verifying the version, also verify that your functions work as expected.

## Swap slots

If you use a staging slot to deploy your code project and update your settings, swap the staging slot into production. For more information, see [Swap slots](<../../08_Deployment_and_Integration/functions_deployment_slots/06_Swap_slots.md#swap-slots>).
