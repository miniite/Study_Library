---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code/15_Create_your_template"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions - Create your template

[← Function access keys](<14_Function_access_keys.md>) · [Validate your template →](<16_Validate_your_template.md>) · section 15/17 of [Automate resource deployment for your function app in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/17)** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Experts with Bicep or ARM templates can manually code their deployments by using a simple text editor. For the rest of us, several options make the development process easier:

+ **Visual Studio Code**: Extensions are available to help you work with both [Bicep files](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-bicep) and [ARM templates](https://marketplace.visualstudio.com/items?itemName=msazurermtools.azurerm-vscode-tools). Use these tools to help make sure that your code is correct. They provide some [basic validation](<16_Validate_your_template.md#validate-your-template>).

+ **Azure portal**: When you [create your function app and related resources in the portal](<../functions_create_function_app_portal/_index.md>), the final **Review + create** screen has a **Download a template for automation** link. 

    ![Download template link from the Azure Functions creation process in the Azure portal.](<../../_media/portal_download_template_3c5243.png>)
    
    This link shows you the ARM template generated based on the options you chose in portal. This template can seem a bit complex when you're creating a function app with many new resources. However, it can provide a good reference for how your ARM template might look.
