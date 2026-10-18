---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/enable_customer_managed_key/04_Customer_managed_key_and_continuou"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Encrypt Azure Data Factory with customer-managed keys - Customer managed key and continuous integration and continuous deployment

[← Enable customer-managed keys](<03_Enable_customer_managed_keys.md>) · [overview ↑](<_index.md>) · section 4/4 of [Encrypt Azure Data Factory with customer-managed keys](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Enhance Data Factory security with Bring Your Own Key (BYOK)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key](https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, CMK configuration is not included in the factory Azure Resource Manager (ARM) template. To include the customer managed key encryption settings in ARM template for continuous integration (CI/CD):

1. Ensure the factory is in Git mode
1. Navigate to management portal - customer managed key section
1. Check _Include in ARM template_ option

  ![Screenshot of including customer managed key setting in ARM template.](<../../_media/07_include_in_template_f27863.png>)

The following settings will be added in ARM template. These properties can be parameterized in Continuous Integration and Delivery pipelines by editing the [Azure Resource Manager parameters configuration](<../../13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_resource_mana/_index.md>)

  ![Screenshot of including customer managed key setting in Azure Resource Manager template.](<../../_media/08_template_with_customer_managed_key_e51894.png>)

> **Note**
> Adding the encryption setting to the ARM templates adds a factory-level setting that will override other factory level settings, such as git configurations, in other environments. If you have these settings enabled in an elevated environment such as UAT or PROD, refer to [Global Parameters in CI/CD](<../../06_Control_Flow_Parameters_and_Triggers/author_global_parameters.md#cicd>).

## Related content

Go through the [tutorials](<../../03_Tutorials/tutorial_copy_data_dot_net/_index.md>) to learn about using Data Factory in more scenarios.
