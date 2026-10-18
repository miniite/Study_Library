---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/how_to_manage_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-manage-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Azure Data Factory settings and preferences

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-manage-settings)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage Azure Data Factory settings and preferences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-manage-settings](https://learn.microsoft.com/en-us/azure/data-factory/how-to-manage-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

You can change the default settings of your Azure Data Factory to meet your own preferences. 
Azure Data Factory settings are available in the Settings menu in the top right section of the global page header as indicated in the screenshot below. 

![Screenshot of settings gear in top right corner of page banner.](<../_media/azure_data_factory_settings_1_39cbf0.png>)

Clicking the **Settings** gear button will open a flyout. 

![Screenshot of settings flyout with three setting options.](<../_media/azure_data_factory_settings_2_d1b0f7.png>)

Here you can find the settings and preferences that you can set for your data factory. 

## Theme

Choose your theme to change the look of the Azure Data Factory studio.

![Screenshot of settings flyout with the Theme section highlighted.](<../_media/azure_data_factory_settings_7_2a4284.png>)

Use the toggle button to select your data factory theme. This setting controls the look of your data factory. 

![Screenshot of settings flyout with the Theme switched to Dark theme.](<../_media/azure_data_factory_settings_8_27f4f9.png>)

To apply changes, select your **Theme** and make sure to hit the **Ok** button. Your page will reflect the changes made. 

> **Note**
> The new Dark theme is currently in public preview and is only available in Azure Data Factory.

## Language and Region

Choose your language and the regional format that will influence how data such as dates and currency will appear in your data factory. 

### Language

Use the drop-down list to select from the list of available languages. This setting controls the language you see for text throughout your data factory. There are 18 languages supported in addition to English. 

![Screenshot of drop-down list of languages that users can choose from.](<../_media/azure_data_factory_settings_3_d197df.png>)

To apply changes, select a language and make sure to hit the **Apply** button. Your page will refresh and reflect the changes made. 

![Screenshot of Apply button in the bottom left corner to make language changes.](<../_media/azure_data_factory_settings_4_a112f1.png>)

> **Note**
> Applying language changes will discard any unsaved changes in your data factory. 

### Regional Format

Use the drop-down list to select from the list of available regional formats. This setting controls the way dates, time, numbers, and currency are shown in your data factory. 

The default shown in **Regional format** will automatically change based on the option you selected for **Language**. You can still use the drop-down list to select a different format. 

![Screenshot of drop-down list of regional formats that users can choose from. ](<../_media/azure_data_factory_settings_5_4bb70d.png>)

For example, if you select **English** as your language and select **English (United States)** as the regional format, currency will be show in U.S. (United States) dollars. If you select **English** as your language and select **English (Europe)** as the regional format, currency will be show in euros. 

To apply changes, select a **Regional format** and make sure to hit the **Apply** button. Your page will refresh and reflect the changes made. 

![Screenshot of Apply button in the bottom left corner to make regional format changes.](<../_media/azure_data_factory_settings_6_f7f904.png>)

> **Note**
> Applying regional format changes will discard any unsaved changes in your data factory.

## Factory Settings

Additionally, you can set specific settings for your Data Factory. In the **Navigate** tab, you'll find **Factory settings** under **General**. In your Factory settings, you can adjust a few settings.

![Screenshot of general Factory settings.](<../_media/azure_data_factory_settings_9_ab50da.png>)

* **Show billing report**

You can select your preferences for your billing report under **Show billing report**. Choose to see your billing **by pipeline** or **by factory**. By default, this setting will be set to **by factory**.

* **Factory environment**

You can set different environment labels for your factory. Choose from **Development**, **Test**, or **Production**. By default, this setting will be set to **None**.

* **Staging**

You can set your **default staging linked service** and **default staging storage folder**. This can be overridden in your factory resource. 

## Related content
- [Manage the ADF preview experience](<how_to_manage_studio_preview_exp/_index.md>)
- [Introduction to Azure Data Factory](<../01_Overview_and_Migration/introduction/_index.md>)
- [Build a pipeline with a copy activity](<../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>)
- [Build a pipeline with a data transformation activity](<../03_Tutorials/tutorial_transform_data_spark_powershell/_index.md>)
