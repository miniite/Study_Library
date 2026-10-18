---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/pipelines_disaster_recovery/03_Considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines - Considerations

[← Scenario details](<02_Scenario_details.md>) · [Deploy this scenario →](<04_Deploy_this_scenario.md>) · section 3/5 of [Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about automated and user-managed business continuity and disaster recovery (BCDR) methods for Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery](https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These considerations implement the pillars of the Azure Well-Architected Framework, which is a set of guiding tenets that you can use to improve the quality of a workload. For more information, see [Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/).

### Reliability

Reliability helps ensure that your application can meet the commitments that you make to your customers. For more information, see [Design review checklist for Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist).

Azure Data Factory and Azure Synapse Analytics pipelines are mainstream Azure services that support availability zones. They're designed to provide the right level of resiliency and flexibility along with ultra-low latency.

The user-managed recovery approach allows you to continue operations if there are any maintenance events, outages, or human errors in the primary region. By using CI/CD, Azure Data Factory and Azure Synapse Analytics pipelines can integrate to a Git repository and deploy to a secondary region for immediate recovery.

### Cost Optimization

Cost Optimization focuses on ways to reduce unnecessary expenses and improve operational efficiencies. For more information, see [Design review checklist for Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist).

User-managed recovery integrates Azure Data Factory with Git by using CI/CD. It optionally uses a secondary DR region that has all the necessary infrastructure configurations as a backup. This scenario might incur added costs. To estimate costs, use the [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator).

For examples of Azure Data Factory and Azure Synapse Analytics pricing, see the following articles:

- [Understand Azure Data Factory pricing through examples](https://learn.microsoft.com/en-us/azure/data-factory/pricing-concepts)
- [Azure Synapse Analytics pricing](https://azure.microsoft.com/pricing/details/synapse-analytics)

### Operational Excellence

Operational Excellence covers the operations processes that deploy an application and keep it running in production. For more information, see [Design review checklist for Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist).

By using the user-managed CI/CD recovery approach, you can integrate to Azure Repos or GitHub. For more information, see [Best practices for CI/CD](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery#best-practices-for-cicd).
