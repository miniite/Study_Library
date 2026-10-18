---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy and transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365](https://learn.microsoft.com/en-us/azure/data-factory/connector-dynamics-crm-office-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).
This article outlines how to use a copy activity in Azure Data Factory or Synapse pipelines to copy data from and to Dynamics 365 (Microsoft Dataverse) or Dynamics CRM, and use a data flow to transform data in Dynamics 365 (Microsoft Dataverse) or Dynamics CRM. To learn more, read the [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) and the [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is) introduction articles.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Dynamics CRM connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-dynamics-crm-overview).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create a linked service to Dynamics 365 (Microsoft Dataverse) or Dynamics CRM using UI](<03_Create_a_linked_service_to_Dynamic.md>)
4. [Linked service properties](<04_Linked_service_properties.md>)
5. [Dataset properties](<05_Dataset_properties.md>)
6. [Copy activity properties](<06_Copy_activity_properties.md>)
7. [Retrieving data from views](<07_Retrieving_data_from_views.md>)
8. [Data type mapping for Dynamics](<08_Data_type_mapping_for_Dynamics.md>)
9. [Writing data to a lookup field](<09_Writing_data_to_a_lookup_field.md>)
10. [Writing data to a lookup field via alternative keys](<10_Writing_data_to_a_lookup_field_via.md>)
11. [Mapping data flow properties](<11_Mapping_data_flow_properties.md>)
