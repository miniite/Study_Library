---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops/08_How_do_you_achieve_DataOps_in_Azur"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory - How do you achieve DataOps in Azure Data Factory? - Unit testing

[← How do you achieve DataOps in Azure Data Factory? - Selective deployment](<07_How_do_you_achieve_DataOps_in_Azur.md>) · [How do you achieve DataOps in Azure Data Factory? - Automated testing →](<09_How_do_you_achieve_DataOps_in_Azur.md>) · section 8/11 of [Applying DataOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unit testing is an important part of the process of developing new pipelines or editing existing data factory artifacts, which focuses on testing components of the code. Data Factory allows for individual unit testing at both the pipeline and data flow artifact level by using the pipeline [debug feature](<../iterative_development_debugging.md#debugging-a-pipeline>).

![Screenshot showing the pipeline editor canvas with the debug option.](<../../_media/pipeline_debugging_10e5f5.png>)

When developing data flows, you'll be able to gain insights into each individual transformation and code change by using the [data preview feature](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_debug_mode/_index.md>) to achieve unit testing before deploying your changes to production.

![Screenshot showing the data preview feature.](<../../_media/data_preview_feature_3a015a.png>)

The service provides live and interactive feedback of your pipeline activities in the UI when debugging and unit testing in Azure Data Factory.
