---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/09_Change_Data_Capture/concepts_change_data_capture_resource"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/09_Change_Data_Capture"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture-resource"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture resource overview

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture-resource)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn more about the change data capture resource in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture-resource](https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture-resource); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Adapting to the cloud-first big data world can be incredibly challenging for data engineers who are responsible for building complex data integration and ETL pipelines. 

Azure Data Factory is introducing a new mechanism to make the life of a data engineer easier. 

By automatically detecting data changes at the source without requiring complex designing or coding, ADF is making it a breeze to scale these processes. Change Data Capture will now exist as a **new native top-level resource** in the Azure Data Factory studio where data engineers can quickly configure continuously running jobs to process big data at scale with extreme efficiency. 

The new Change Data Capture resource in ADF allows for full fidelity change data capture that continuously runs in near real-time through a guided configuration experience. 

![Screenshot of new top-level resource in Factory Resources panel.](<../_media/change_data_capture_resource_1_52e13a.png>)

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=add55f05-eabf-4185-8db6-aef373d635f1]

> **Note**
> The Change Data Capture resource in Azure Data Factory is currently in public preview

## Supported data sources

* Avro
* Azure Cosmos DB (SQL API)
* Azure SQL Database
* Azure SQL Managed Instance
* Delimited Text
* JSON
* ORC
* Parquet
* SQL Server
* XML
* Snowflake

## Supported targets

* Avro
* Azure SQL Database
* SQL Managed Instance
* Delimited Text
* Delta
* JSON
* ORC
* Parquet
* Azure Synapse Analytics

## Known limitations
* Currently, when creating source/target mappings, each source and target is only allowed to be used once. 
* Complex types are currently unsupported.
* Self-hosted integration runtime (SHIR) is currently unsupported.

For more information on known limitations and troubleshooting assistance, please reference [this troubleshooting guide](<../11_Monitoring_Troubleshooting_and_Cost/change_data_capture_troubleshoot.md>).

## Azure Synapse Analytics as Target
When using Azure Synapse Analytics as target, the **Staging Settings** is available on the main table canvas. Enabling staging is mandatory when selecting Azure Synapse Analytics as the target. This significantly enhances write performance by utilizing performant bulk loading capability such as COPY INTO command. **Staging Settings** can be configured in two ways: utilizing **Factory settings** or opting for a **Custom settings**. **Factory settings** apply at the factory level. For the first time, if these settings aren't configured, you'll be directed to the global staging setting section for configuration. Once set, all CDC top-level resources will adopt this configuration. **Custom settings** is scoped only for the CDC resource for which it is configured and overrides the **Factory settings**.

> **Note**
> As we utilize the COPY INTO command to transfer data from the staging location to Azure Synapse Analytics, it is advisable to ensure that all required permissions are pre-configured within Azure Synapse Analytics.

> **Note**
> We always use the last published configuration when starting a CDC. For running CDCs, while your data is being processed, you will be billed 4 v-cores of General Purpose Data Flows.

## Related content
- [Learn how to set up a change data capture resource](<../13_Authoring_Deployment_and_Scenarios/how_to_change_data_capture_resource/_index.md>).
- [Learn how to set up a change data capture resource with schema evolution](<../13_Authoring_Deployment_and_Scenarios/how_to_change_data_capture_resource_with_sche.md>).
