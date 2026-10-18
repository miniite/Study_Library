---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops/04_How_do_you_achieve_DataOps_in_Azur"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory - How do you achieve DataOps in Azure Data Factory? - Live mode and Git version control

[← How do you achieve DataOps in Azure Data Factory? - "Code" in Azure Data Factory](<03_How_do_you_achieve_DataOps_in_Azur.md>) · [How do you achieve DataOps in Azure Data Factory? - Setting up GitHub and Azure DevOps integration →](<05_How_do_you_achieve_DataOps_in_Azur.md>) · section 4/11 of [Applying DataOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every factory has one single source of truth: pipelines, linked services, and trigger definitions stored within the service. This source of truth is what the pipeline runs execute and what determines the behaviors of triggers. If you are in live mode, every time you publish, you directly modify the single source of truth. The following image shows what the **Publish All** button looks like in live mode.

![Screenshot showing the Publish All button in live mode.](<../../_media/publish_button_live_mode_c824c4.png>)

Live mode can be convenient for single person working on side projects, as it allows developers to see immediate effects of their code changes. However, it's discouraged for a team of developers working on production-level work projects. The dangers include fat fingers, accidental deletions of critical resources, publishing of untested codes, etc., just to name a few.
When working on mission critical projects and platforms, consider bringing in a Git repository and use the Git mode in data factory to streamline the development process. [Version control](<../source_control/05_Version_control.md#version-control>) and gated check-in capabilities of the Git mode helps you prevent most, if not all, of the accidents associated with touching live mode directly.

> **Note**
> In Git mode, the **Publish** or **Publish All** button will be replaced by **Save** or **Save All**, and your changes are committed to your own branches (not directly changing the live code bases).
