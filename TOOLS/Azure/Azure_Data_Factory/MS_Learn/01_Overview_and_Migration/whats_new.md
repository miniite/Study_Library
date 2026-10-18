---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/whats_new"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/whats-new"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What's new in Azure Data Factory

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/whats-new)

<!-- explainer:start -->
> **From Microsoft Learn** - This page highlights new features and recent improvements for Azure Data Factory. Data Factory is a managed cloud service that's built for complex hybrid extract-transform-and-load (ETL), extract-load-and-transform (ELT), and data integration projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/whats-new](https://learn.microsoft.com/en-us/azure/data-factory/whats-new); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory is improved on an ongoing basis. To stay up to date with the most recent developments, this article provides you with information about:

- The latest releases.
- Known issues.
- Bug fixes.
- Deprecated functionality.
- Plans for changes.

For older months' updates, refer to the [What's new archive](https://learn.microsoft.com/en-us/azure/data-factory/whats-new-archive).

Check out our [What's New video archive](https://www.youtube.com/playlist?list=PLt4mCx89QIGS1rQlNt2-7iuHHAKSomVLv) for all of our monthly update videos.

>**Tip**
>Also check [what's new for Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/fundamentals/whats-new?toc=%2Ffabric%2Fdata-factory%2Ftoc.json#data-factory-in-microsoft-fabric)

## March 2026

### Migration
- Upgrading your Azure Data Factory pipelines to Fabric. [Learn more](<how_to_upgrade_your_azure_data_factory_pipeli/_index.md>).
- Upgrading your Azure Synapse Analytics pipelines to Fabric. [Learn more](<how_to_upgrade_your_azure_synapse_analytics_p.md>).

## January 2026

### Migration
Assessing Synapse pipelines for migration to Fabric. [Learn more](<how_to_assess_your_synapse_pipelines_for_upgr.md>).

## December 2025

### Data movement

HDInsight Hive activity now supports Managed Identity authentication to ADLS Gen2 Storage accounts for Bring Your Own Compute. [Learn more](<../07_Mapping_Data_Flows_and_Transforms/compute_linked_services/_index.md>).

## October 2025

### Data movement

HDInsight Hive activity now supports Managed Identity authentication to ADLS Gen2 Storage accounts for Bring Your Own Compute. [Learn more](<../07_Mapping_Data_Flows_and_Transforms/compute_linked_services/_index.md>).

## August 2025

### Data flow

We're updating Azure Data Factory Mapping Data Flows to use to use Spark 3.4.

## August 2024

### Data movement

HDInsight On-demand Spark activity now supports Managed Identity authentication. [Learn more](<../05_Connectors_and_Data_Movement/connector_azure_table_storage/_index.md>).

## June 2025

### Data movement

Azure Data Factory Connector Upgrade Advisor now supports additional connectors. [Learn more](<../05_Connectors_and_Data_Movement/connector_upgrade_advisor.md>).

## May 2025

### Migration

Mounting your Azure Data Factory in Fabric is now generally available. [Learn more](https://learn.microsoft.com/en-us/fabric/data-factory/tutorial-bring-azure-data-factory-to-fabric).

## June 2024

### Data movement

The new ServiceNow connector provides improved native support in Copy and Lookup activities. [Learn more](<../05_Connectors_and_Data_Movement/connector_servicenow/_index.md>)

## April 2024

### Data flow

We're updating Azure Data Factory Mapping Data Flows to use Spark 3.3.

### Data movement

Pipeline activity limit lifted to 80 activities. [Learn more](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/data-factory-increases-maximum-activities-per-pipeline-to-80/ba-p/4096418)

## March 2024

### Data movement

- PostgreSQL Connector available for Copy activity with improved native PostgreSQL support and better copy performance. [Learn more](<../05_Connectors_and_Data_Movement/connector_postgresql/_index.md>) 
- Google BigQuery Connector available for Copy activity with improved native support and better copy performance. [Learn more](<../05_Connectors_and_Data_Movement/connector_google_bigquery/_index.md>)
- Snowflake Connector available for Copy activity with support for Basic and Key pair authentication for both source and sink. [Learn more](<../05_Connectors_and_Data_Movement/connector_snowflake/_index.md>)
- New connectors available for Microsoft Fabric Warehouse, for Copy, Lookup, Get Metadata, Script and Stored procedure activities. [Learn more](<../05_Connectors_and_Data_Movement/connector_microsoft_fabric_warehouse/_index.md>)

## February 2024

### Data movement

- MySQL Connector driver upgrade available for Copy activity. [Learn more](<../05_Connectors_and_Data_Movement/connector_mysql/_index.md>)
- MariaDB Connector driver upgrade available for Copy activity. [Learn more](<../05_Connectors_and_Data_Movement/connector_mariadb/_index.md>)
- We added native UI support of parameterization for the following linked services: SAP HANA; MariaDB; Google BigQuery. [Learn more](<../06_Control_Flow_Parameters_and_Triggers/parameterize_linked_services.md#supported-linked-service-types>)

## January 2024

### Data movement

- The new Salesforce connector now supports OAuth authentication on Bulk API 2.0 for both source and sink. [Learn more](<../05_Connectors_and_Data_Movement/connector_salesforce/_index.md>)
- The new Salesforce Service Cloud connector now supports OAuth authentication on Bulk API 2.0 for both source and sink. [Learn more](<../05_Connectors_and_Data_Movement/connector_salesforce_service_cloud/_index.md>) 
- The Google Ads connector now supports upgrading to the newer driver version with the native Google Ads Query Language (GAQL). [Learn more](<../05_Connectors_and_Data_Movement/connector_google_adwords/06_Upgrade_the_Google_Ads_driver_vers.md#upgrade-the-google-ads-driver-version>) 

### Region expansion 

Azure Data Factory is now available in Israel Central and Italy North. You can co-locate your ETL workflow in this new region if you are utilizing the region for storing and managing your modern data warehouse. [Learn more](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/continued-region-expansion-azure-data-factory-is-generally/ba-p/4029391) 

## November 2023

### Continuous integration and continuous deployment

Azure Data Factory now supports Azure DevOps Server 2022 for Git integration, including on-premises ADO server. [Learn more](<../13_Authoring_Deployment_and_Scenarios/source_control/_index.md>)

## October 2023

### Data movement

General Availability of Time to Live (TTL) for Managed Virtual Network [Learn more](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/general-availability-of-time-to-live-ttl-for-managed-virtual/ba-p/3922218)

### Region expansion

Azure Data Factory is generally available in Poland Central [Learn more](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/continued-region-expansion-azure-data-factory-is-generally/ba-p/3965769)

## Related content

- [What's new archive](https://learn.microsoft.com/en-us/azure/data-factory/whats-new-archive)
- [What's New video archive](https://www.youtube.com/playlist?list=PLt4mCx89QIGS1rQlNt2-7iuHHAKSomVLv)
- [Blog - Azure Data Factory](https://techcommunity.microsoft.com/t5/azure-data-factory/bg-p/AzureDataFactoryBlog)
- [Stack Overflow forum](https://stackoverflow.com/questions/tagged/azure-data-factory)
- [X](https://x.com/AzDataFactory?ref_src=twsrc%5Egoogle%7Ctwcamp%5Eserp%7Ctwgr%5Eauthor)
- [Videos](https://www.youtube.com/channel/UC2S0k7NeLcEm5_IhHUwpN0g/featured)
