---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops/10_How_do_you_achieve_DataOps_in_Azur"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory - How do you achieve DataOps in Azure Data Factory? - Other CI/CD frameworks for Azure Data Factory

[← How do you achieve DataOps in Azure Data Factory? - Automated testing](<09_How_do_you_achieve_DataOps_in_Azur.md>) · [Data governance in Azure Data Factory →](<11_Data_governance_in_Azure_Data_Fact.md>) · section 10/11 of [Applying DataOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As described previously, built-in Git integration is available natively through the Azure Data Factory UI including merging, branching, comparison, and publication. However, there are other useful CI/CD frameworks that are popular in the Azure community, which provide alternative mechanisms to provide similar capabilities. The Azure Data Factory Git methodology is based on ARM templates, whereas frameworks like [ADFTools by Kamil Nowinski](https://marketplace.visualstudio.com/items?itemName=SQLPlayer.DataFactoryTools) take a different approach by relying on individual JSON artifacts from your factory instead. Data engineers who are savvy in Azure DevOps and prefer to work in that environment (as opposed to the ARM-based UI approach that the service offers out of the box) may find that this framework works well for them and for common scenarios like partial deployments. This framework can also simplify handling of triggers when deploying into environments that have running trigger states.
