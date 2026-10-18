---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/pipelines_disaster_recovery/02_Scenario_details"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines - Scenario details

[← Architecture](<01_Architecture.md>) · [Considerations →](<03_Considerations.md>) · section 2/5 of [Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about automated and user-managed business continuity and disaster recovery (BCDR) methods for Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery](https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory and Azure Synapse Analytics pipelines store artifacts that include the following types of data:

- Metadata such as pipelines, datasets, linked services, integration runtimes (IRs), and triggers

- Monitoring data such as pipeline runs, trigger runs, and activity runs

Disasters can occur in various forms, such as hardware failures, natural events, or software failures caused by human error or cyberattacks. Depending on the type of failure, the geographic impact might be regional or global. When you plan a DR strategy, consider both the nature of the disaster and its potential geographic scope.

BCDR in Azure operates under a shared responsibility model. Azure provides the foundational infrastructure and platform services, but many Azure offerings require you to actively configure your DR strategies.

You can use the following recommended practices to achieve BCDR for Azure Data Factory and Azure Synapse Analytics pipelines under various failure scenarios. For implementation, see [Deploy this scenario](#deploy-this-scenario).

### Automated recovery with Azure DR

When you [configure automated recovery](#deploy-this-scenario) with backup and DR, a complete outage in an Azure region that has a paired region triggers Azure Data Factory or Azure Synapse Analytics pipelines to automatically fail over to the paired region. Exceptions include Southeast Asia and Brazil regions, where data residency requirements require data to stay in those regions.

In DR failover, Azure Data Factory recovers the production pipelines. If you need to validate your recovered pipelines, you can back up the Azure Resource Manager templates for your production pipelines in secret storage and compare the recovered pipelines to the backups.

The Azure Global team conducts regular BCDR drills, and Azure Data Factory and Azure Synapse Analytics participate in these drills. The BCDR drill simulates a region failure and fails over Azure services to a paired region without any customer involvement. For more information about the BCDR drills, see [Testing of services](https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program#testing-and-drills).

### User-managed redundancy with CI/CD

To achieve BCDR if a complete regional failure occurs, you must have an Azure Data Factory or Azure Synapse workspace provisioned in a secondary region. In cases of accidental deletion, service outages, or internal maintenance events affecting Azure Data Factory or Azure Synapse Analytics pipelines, you can recover the pipelines manually by using Git integration and CI/CD workflows.

Optionally, you can use an active/passive implementation. The primary region handles normal operations and remains active. Promoting the secondary DR region to the primary region requires preplanned steps that vary according to the specific implementation. These steps ensure a smooth transition and minimal disruption if a regional failure occurs. In this case, all the necessary configurations for infrastructure are available in the secondary region, but they aren't provisioned.

### Potential use cases

User-managed redundancy is useful in the following scenarios:

- Accidental deletion of pipeline artifacts because of human error
- Extended outages or maintenance events that don't trigger BCDR because there's no disaster reported

You can quickly move your production workloads to other regions and not be affected.
