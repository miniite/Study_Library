---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory

**Learn page, split into 11 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory is Microsoft’s Data Integration and ETL service in the cloud. This paper provides guidance for DataOps in data factory. It isn't intended to be a complete tutorial on CI/CD, Git, or DevOps. Rather, you'll find the data factory team’s guidance for achieving DataOps in the service with references to detailed implementation links for data factory deployment best practices, factory management, and governance. There's a resources section at the end of this paper with links to tutorials.

## Sections (read in order)

1. [What is DataOps?](<01_What_is_DataOps.md>)
2. [How do you achieve DataOps in Azure Data Factory?](<02_How_do_you_achieve_DataOps_in_Azur.md>)
3. [How do you achieve DataOps in Azure Data Factory? - "Code" in Azure Data Factory](<03_How_do_you_achieve_DataOps_in_Azur.md>)
4. [How do you achieve DataOps in Azure Data Factory? - Live mode and Git version control](<04_How_do_you_achieve_DataOps_in_Azur.md>)
5. [How do you achieve DataOps in Azure Data Factory? - Setting up GitHub and Azure DevOps integration](<05_How_do_you_achieve_DataOps_in_Azur.md>)
6. [How do you achieve DataOps in Azure Data Factory? - Continuous integration and continuous delivery (CI/CD)](<06_How_do_you_achieve_DataOps_in_Azur.md>)
7. [How do you achieve DataOps in Azure Data Factory? - Selective deployment](<07_How_do_you_achieve_DataOps_in_Azur.md>)
8. [How do you achieve DataOps in Azure Data Factory? - Unit testing](<08_How_do_you_achieve_DataOps_in_Azur.md>)
9. [How do you achieve DataOps in Azure Data Factory? - Automated testing](<09_How_do_you_achieve_DataOps_in_Azur.md>)
10. [How do you achieve DataOps in Azure Data Factory? - Other CI/CD frameworks for Azure Data Factory](<10_How_do_you_achieve_DataOps_in_Azur.md>)
11. [Data governance in Azure Data Factory](<11_Data_governance_in_Azure_Data_Fact.md>)
