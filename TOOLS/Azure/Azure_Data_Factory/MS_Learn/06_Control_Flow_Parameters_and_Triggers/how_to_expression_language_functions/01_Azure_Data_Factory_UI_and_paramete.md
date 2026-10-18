---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_expression_language_functions/01_Azure_Data_Factory_UI_and_paramete"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters, expressions, and functions in Azure Data Factory - Azure Data Factory UI and parameters

[← overview](<_index.md>) · [Parameter concepts →](<02_Parameter_concepts.md>) · section 1/4 of [Use parameters, expressions, and functions in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This How To article provides information about expressions and functions that you can use in creating data factory entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/how-to-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can find the parameter creation and assignment in the Azure Data Factory user interface (UI) for pipelines, datasets, and data flows.

1. In the [Azure Data Factory studio](https://adf.azure.com/), go to the **Authoring Canvas** and edit a pipeline, dataset, or data flow.

1. Select the blank canvas to bring up pipeline settings. Don't select any activity. You might need to pull up the setting pane from the bottom of the canvas because it might be collapsed.

1. Select the **Parameters** tab and select **+ New** to add parameters.

    ![Screenshot that shows a pipeline setting showing how to define parameters in a pipeline.](<../../_media/01_create_parameter_4b5c38.png>)

You can also use parameters in linked services by selecting **Add dynamic content** next to the property you want to parameterize.

**Azure Data Factory**

![Screenshot highlighting the dynamic content link under the fully qualified domain name box in the linked service.](<../../_media/parameterize_linked_services_image_1_56ac98.png>)

![Screenshot highlighting the dynamic content box and the + button to create a new parameter.](<../../_media/parameterize_linked_services_image_2_0ed352.png>)

**Azure Synapse**

![Screenshot highlighting the dynamic content link under the database name box in the linked service.](<../../_media/parameterize_linked_services_image_1_syn_d41b05.png>)
![Screenshot highlighting the + button to create a new parameter.](<../../_media/parameterize_linked_services_image_2_syn_4cee2c.png>)

---
