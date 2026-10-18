---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/pipelines_disaster_recovery/01_Architecture"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines - Architecture

[← overview](<_index.md>) · [Scenario details →](<02_Scenario_details.md>) · section 1/5 of [Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about automated and user-managed business continuity and disaster recovery (BCDR) methods for Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery](https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Diagram that shows availability zones and regions for Azure Synapse Analytics and Azure Data Factory pipelines BCDR.](<../../_media/pipelines_disaster_recovery_a00d0a.svg>)
   The image shows two regions. The first region is labeled Git repo with CI/CD. It has three availability zones. Azure Data Factory, Azure Synapse Analytics pipelines, Azure Repos, and GitHub span the three zones. The second region is an exact duplicate of the first region. An arrow labeled To meet business continuity and recovery goals points from the first region to the second region.

*Download a [Visio file](https://arch-center.azureedge.net/azure-synapse-data-factory.vsdx) of this architecture.*

### Workflow

- Azure Data Factory and Azure Synapse Analytics pipelines achieve resiliency by using Azure regions and Azure availability zones.

  - Each Azure region has a set of datacenters that are deployed within a latency-defined perimeter.

  - Azure availability zones are physically separate locations within each Azure region. The zones can tolerate local failures.

  - All Azure regions and availability zones are connected through a dedicated, regional low-latency network and a high-performance network.

  - All availability zone-enabled regions have at least three separate availability zones to ensure resiliency.

- When a datacenter, part of a datacenter, or an availability zone in a region fails, zone-resilient Azure Data Factory and Azure Synapse Analytics pipelines fail over with zero downtime.

### Components

- [Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction) is a cloud-based data integration service designed to help you manage and automate data workflows at scale. In this architecture, it orchestrates data movement and transformation workflows and supports resiliency and recovery through region-paired automated failover and CI/CD-based user-managed recovery.

- [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is) is a unified platform for big data and data warehousing that's designed to help you analyze vast amounts of data quickly and efficiently.

  - [Azure Synapse Analytics pipelines](https://learn.microsoft.com/en-us/azure/synapse-analytics/get-started-pipelines) is a data integration and orchestration feature within Azure Synapse Analytics that you can use to build, manage, and automate workflows for moving and transforming data. In this architecture, Azure Synapse Analytics pipelines manage data workflows and support BCDR by enabling zone-redundancy, integration with Git repositories, and automated or user-managed recovery approaches.

- [GitHub](https://docs.github.com/get-started/start-your-journey/about-github-and-git) is a cloud-based platform that helps developers collaborate, manage code, and track changes in software projects by using Git. In this architecture, GitHub stores pipeline artifacts and enables automated deployment to secondary regions as part of the user-managed recovery strategy.

- [Azure Repos](https://learn.microsoft.com/en-us/azure/devops/repos/get-started/what-is-repos) is a set of version control tools that you can use to manage your code. In this architecture, it functions similarly to GitHub by providing source control and CI/CD integration for Azure Data Factory and Azure Synapse Analytics pipelines to support manual DR and failover readiness.
