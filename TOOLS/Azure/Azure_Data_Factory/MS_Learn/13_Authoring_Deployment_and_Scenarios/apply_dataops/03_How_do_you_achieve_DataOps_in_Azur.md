---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops/03_How_do_you_achieve_DataOps_in_Azur"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory - How do you achieve DataOps in Azure Data Factory? - "Code" in Azure Data Factory

[← How do you achieve DataOps in Azure Data Factory?](<02_How_do_you_achieve_DataOps_in_Azur.md>) · [How do you achieve DataOps in Azure Data Factory? - Live mode and Git version control →](<04_How_do_you_achieve_DataOps_in_Azur.md>) · section 3/11 of [Applying DataOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All artifacts in Azure Data Factory, whether they're pipelines, linked services, triggers, etc. have corresponding “code” representations in JSON behind the visual UI integration. These artifacts act in compliance with [Azure Resource Manager templates](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview) standards. You can find the code by clicking on the bracket icon on the top right of the canvas. Sample JSON “code” would look like this:

![Screenshot showing the View JSON button on the pipeline UI.](<../../_media/view_json_button_021084.png>)

![Screenshot showing example JSON for a pipeline.](<../../_media/json_example_283fe0.png>)
