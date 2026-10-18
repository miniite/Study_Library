---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/pipelines_disaster_recovery/04_Deploy_this_scenario"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines - Deploy this scenario

[← Considerations](<03_Considerations.md>) · [Related resources →](<05_Related_resources.md>) · section 4/5 of [Business continuity and disaster recovery for Azure Data Factory and Azure Synapse Analytics pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about automated and user-managed business continuity and disaster recovery (BCDR) methods for Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery](https://learn.microsoft.com/en-us/azure/data-factory/pipelines-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Take the following actions to set up automated or user-managed DR for Azure Data Factory and Azure Synapse Analytics pipelines.

### Set up automated recovery

In Azure Data Factory, you can set the Azure IR region for your activity run or dispatch in the **IR setup**. To enable automatic failover if a complete regional outage occurs, set the **Region** to **Auto Resolve**.

![Screenshot that shows how to select Auto Resolve to enable automatic failover in the IR setup.](<../../_media/integration_runtime_c6cc17.svg>)
   The image shows a screenshot of Auto Resolve in Azure Data Factory. The top of the page shows IR setup. There are three tabs: Settings, Virtual Network, and Data flow runtime. The page is toggled to Settings. A short description reads: The Azure Data Factory manages the IR in Azure to connect to required data source/destination or external compute in public network. The compute resource is elastically allocated based on performance requirement of activities. Beneath this short description are four fields: Name, Description, Type, and Region. The Name field is populated with integrationRuntime1. The Description field is empty. The Type field is populated with Azure. The Region field is populated with Auto Resolve and shows a drop-down menu that filters out regions.

When you select **Auto Resolve** as the IR region, the IR fails over automatically to the paired region. For other specific location regions, you can create a secondary data factory in another region and use CI/CD to provision your data factory from the Git repository.

- For managed virtual networks, you must manually switch to the secondary region.

- Azure managed automatic failover doesn't apply to a self-hosted integration runtime (SHIR) because the infrastructure is customer-managed. For guidance about how to set up multiple nodes for higher availability by using a SHIR, see [Create and configure a SHIR](https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime#high-availability-and-scalability).

- To configure BCDR for Azure SQL Server Integration Services (Azure-SSIS) IR, see [Configure Azure-SSIS IR for BCDR](https://learn.microsoft.com/en-us/azure/data-factory/configure-bcdr-azure-ssis-integration-runtime).

Linked services aren't fully enabled after failover because of pending private endpoints in the newer network of the region. You need to configure private endpoints in the recovered region. You can automate private endpoint creation by using the [approval API](https://learn.microsoft.com/en-us/powershell/module/az.network/approve-azprivateendpointconnection).

### Set up user-managed recovery through CI/CD

You can use Git and CI/CD to recover pipelines manually if an Azure Data Factory or Azure Synapse pipeline deletion or outage occurs.

- To use Azure Data Factory pipeline CI/CD, see [CI/CD in Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery) and [Source control in Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/source-control).

- To use Azure Synapse Analytics pipeline CI/CD, see [CI/CD for an Azure Synapse Analytics workspace](https://learn.microsoft.com/en-us/azure/synapse-analytics/cicd/continuous-integration-delivery). Make sure to initialize the workspace first. For more information, see [Source control in Synapse Studio](https://learn.microsoft.com/en-us/azure/synapse-analytics/cicd/source-control).

When you deploy user-managed redundancy by using CI/CD, take the following actions.

#### Disable triggers

Disable triggers in the original primary data factory after it comes back online. You can disable the triggers manually or implement automation to periodically check the availability of the original primary data factory. Disable all triggers on the original primary data factory immediately after the factory recovers.

To use Azure PowerShell to turn Azure Data Factory triggers off or on, see [Sample pre-deployment and post-deployment script](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-sample-script) and [CI/CD improvements related to pipeline triggers deployment](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/ci-cd-improvements-related-to-pipeline-triggers-deployment/ba-p/3605064).

#### Handle duplicate writes

Most extract, transform, and load pipelines are designed to handle duplicate writes because backfill and restatement processes require them. Data sinks that support transparent failover can handle duplicate writes by merging records or by deleting and inserting all records in the specific time range.

For data sinks that change endpoints after failover, primary and secondary storage might have duplicate or partial data. You need to merge the data manually.

#### Check the witness and control the pipeline flow (optional)

In general, you need to design your pipelines to include activities, like fail and lookup activities, for restarting failed pipelines from the point of interest.

1. Add a global parameter in your data factory to indicate the region, such as `region='EastUS'` in the primary data factory and `region='CentralUS'` in the secondary data factory.

1. Create a witness in a third region. The witness can be a REST call or any type of storage. The witness returns the current primary region, such as `'EastUS'`, by default.

1. When a disaster occurs, manually update the witness to return the new primary region, such as `'CentralUS'`.

1. Add an activity in your pipeline to look up the witness and compare the current primary value to the global parameter.

   - If the parameters match, this pipeline runs on the primary region. Proceed with the main processing tasks.

   - If the parameters don't match, this pipeline runs on the secondary region. Only return the result.

> **Note**
> This approach introduces a dependency on the witness lookup into your pipeline. Failure to read the witness halts all pipeline runs.
