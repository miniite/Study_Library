---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_salesforce/07_Salesforce_connector_lifecycle_and"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from and to Salesforce V2 using Azure Data Factory or Azure Synapse Analytics - Salesforce connector lifecycle and upgrade

[← Data type mapping for Salesforce](<06_Data_type_mapping_for_Salesforce.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data from and to Salesforce V2 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to copy data from Salesforce V2 to supported sink data stores or from supported source data stores to Salesforce V2 by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce](https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the release stage and change logs for different versions of the Salesforce connector:

| Version  | Release stage           | Change log |
| :------- | :---------------------- |:---------- |
| Salesforce V1 | Removed | Not applicable. | 
| Salesforce V2 | GA version available | • Support OAuth2ClientCredentials authentication instead of the basic authentication. <br><br> • Support SOQL query only.<br><br>• Support report by selecting a report ID.<br><br>• Support `partitionOption` in the copy activity source.<br><br>• Support `preserveScaleFromSchema` in the copy activity source. <br><br>• `readBehavior` is replaced with `includeDeletedObjects` in the copy activity source or the lookup activity.|

### <a name="upgrade-the-salesforce-linked-service"></a> Upgrade the Salesforce connector from V1 to V2

Here are steps that help you upgrade your Salesforce connector:

1. Configure the connected apps in Salesforce portal by referring to [Prerequisites](<01_Supported_capabilities.md#prerequisites>).

1. Create a new Salesforce linked service and configure it by referring to [Linked service properties](<03_Linked_service_properties.md#linked-service-properties>). You also need to manually update existing datasets that rely on the old linked service, editing each dataset to use the new linked service instead.

1. If you use SQL query in the copy activity source or the lookup activity that refers to the V1 linked service, you need to convert them to the SOQL query. Learn more about SOQL query from [Salesforce as a source type](<05_Copy_activity_properties.md#salesforce-as-a-source-type>) and [Salesforce Object Query Language (SOQL)](https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql.htm).

1. Support `partitionOption` in the copy activity source. For the detailed configuration, see [Salesforce as a source type](<05_Copy_activity_properties.md#salesforce-as-a-source-type>).

1. Support `preserveScaleFromSchema` in the copy activity source. For the detailed configuration, see [Salesforce as a source type](<05_Copy_activity_properties.md#salesforce-as-a-source-type>).

1. `readBehavior` is replaced with `includeDeletedObjects` in the copy activity source or the lookup activity. For the detailed configuration, see [Salesforce as a source type](<05_Copy_activity_properties.md#salesforce-as-a-source-type>).

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
