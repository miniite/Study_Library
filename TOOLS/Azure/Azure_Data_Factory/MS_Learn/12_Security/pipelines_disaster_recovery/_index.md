---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/pipelines_disaster_recovery"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines

**Learn page, split into 5 sections** · `troubleshooting` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about automated and user-managed business continuity and disaster recovery (BCDR) methods for Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery](https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Disasters can be hardware failures, natural disasters, or software failures. The process of preparing for and recovering from a disaster is called disaster recovery (DR). This article describes recommended practices to achieve business continuity and disaster recovery (BCDR) for Azure Data Factory and Azure Synapse Analytics pipelines.

BCDR strategies include availability zone redundancy, automated recovery that Azure DR provides, and user-managed recovery by using continuous integration and continuous delivery (CI/CD).

## Sections (read in order)

1. [Architecture](<01_Architecture.md>)
2. [Scenario details](<02_Scenario_details.md>)
3. [Considerations](<03_Considerations.md>)
4. [Deploy this scenario](<04_Deploy_this_scenario.md>)
5. [Related resources](<05_Related_resources.md>)
