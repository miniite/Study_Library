---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/guidance_for_byod_approach"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/guidance-for-byod-approach"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guidance on using the Bring Your Own Driver (BYOD) approach

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/guidance-for-byod-approach)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides step-by-step guidance for Bring Your Own Driver (BYOD) approach.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/guidance-for-byod-approach](https://learn.microsoft.com/en-us/azure/data-factory/guidance-for-byod-approach); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article provides step-by-step guidance for using connectors with Bring Your Own Driver (BYOD) approach and upgrading from outdated V1 connectors to the latest V2 connectors in scenarios where the BYOD approach is required.

## Guidance on using connectors with BYOD approach 

### Steps

1. **Review Connector Requirements**  
    Visit the Data Factory documentation for the specific connector. Under the **Pre-requisites** section, verify: 
    
    - The supported version of the **client driver**. 
    - The minimum required **SHIR version** for compatibility. 

1. **Install and Configure Self-Hosted Integration Runtime (SHIR)**

    - Set up SHIR on a physical machine or virtual machine within your network. 
    - Follow the official [Microsoft SHIR installation guide](<../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>) to complete setup. 
    
1. **Download the Required Driver Package**

    Navigate to the connector's documentation or driver source to download the appropriate version of the client driver supported for the connector. 

1. **Install the Driver**

    Install the downloaded driver package on the machine where SHIR is running. 

### Related connectors

- [Informix](<connector_informix/_index.md>)
- [Microsoft Access](<connector_microsoft_access/_index.md>)
- [SAP Business Warehouse](<connector_sap_business_warehouse/_index.md>)
- [SAP HANA](<connector_sap_hana/_index.md>)
- [SAP Table](<connector_sap_table/_index.md>)

## Guidance on upgrading connectors with BYOD approach required

### Steps

1. **Review Connector Requirements**  
    Visit the Data Factory documentation for the specific V2 connector. Under the **Pre-requisites** section, verify: 
    
    - The supported version of the **client driver**. 
    - The minimum required **SHIR version** for compatibility. 

1. **Install and Configure Self-Hosted Integration Runtime (SHIR)**

    - Set up SHIR on a physical machine or virtual machine within your network. 
    - Follow the official [Microsoft SHIR installation guide](<../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>) to complete setup. 
    
1. **Download the Required Driver Package**

    Navigate to the connector's documentation or driver source to download the appropriate version of the client driver supported for V2 connector. 

1. **Install the Driver**

    Install the downloaded driver package on the machine where SHIR is running. 

1. **Update Linked Services in Data Factory**

    - Identify existing linked services that currently use the V1 connector (typically via Azure IR or SHIR). 
    - Modify them to: 
      - Use the new SHIR instance. 
      - Set the connector version to **2.0** from 1.0. 

        ![Screenshot of the linked services page.](<../_media/select_version_f38eb8.png>)

1. **Test the Connection**

    Validate connectivity to the data source using the updated linked service with version 2.0 connector. 

1. **Validate Pipeline Functionality**

    Run test executions of your pipelines to confirm they function correctly with the new V2 connector and SHIR setup.

### Related connectors

- [Netezza (version 2.0)](<connector_netezza/_index.md>)
- [Vertica (version 2.0)](<connector_vertica/_index.md>)

## Related content

- [Connector lifecycle overview](<connector_lifecycle_overview.md>)
- [Connector upgrade guidance](<connector_upgrade_guidance.md>) 
- [Connector upgrade advisor](<connector_upgrade_advisor.md>)
- [Connector release stages and timelines](<connector_release_stages_and_timelines.md>)  
- [Connector upgrade FAQ](<connector_deprecation_frequently_asked_questi/_index.md>)
