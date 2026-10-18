---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops/09_How_do_you_achieve_DataOps_in_Azur"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory - How do you achieve DataOps in Azure Data Factory? - Automated testing

[← How do you achieve DataOps in Azure Data Factory? - Unit testing](<08_How_do_you_achieve_DataOps_in_Azur.md>) · [How do you achieve DataOps in Azure Data Factory? - Other CI/CD frameworks for Azure Data Factory →](<10_How_do_you_achieve_DataOps_in_Azur.md>) · section 9/11 of [Applying DataOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are several tools available for automated testing that you can use with Azure Data Factory. Since the service stores objects in the service as JSON entities, it can be convenient to use the open-source .NET unit testing framework NUnit with Visual Studio. Refer to this post [Setup automated testing for Azure Data Factory](https://richardswinbank.net/adf/set_up_automated_testing_for_azure_data_factory) that provides an in-depth explanation of how to set up an automated unit testing environment for your factory. (Special thanks to Richard Swinbank for permission to use this blog.)

Customers can also run **TEST** pipelines with **PowerShell** or **AZ CLI** as part of the CI/CD process for pre and post  deployment steps.

A key strength of data factory lies in its parameterization of data sets. This feature empowers customers to run same pipelines with different data sets to make sure their new development meets all source and destination requirements.

![Screenshot showing the Test Explorer for Azure Data Factory.](<../../_media/test_explorer_0d98d5.png>)
