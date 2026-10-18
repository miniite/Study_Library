---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/03_Delta_extraction_flow"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse via Open Hub using Azure Data Factory or Synapse Analytics - Delta extraction flow

[← SAP BW Open Hub Integration](<02_SAP_BW_Open_Hub_Integration.md>) · [Prerequisites →](<04_Prerequisites.md>) · section 3/8 of [Copy data from SAP Business Warehouse via Open Hub using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to copy data from SAP Business Warehouse (BW) via Open Hub to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SAP BW Open Hub Connector offers two optional properties: `excludeLastRequest` and `baseRequestId` which can be used to handle delta load from Open Hub. 

- **excludeLastRequestId**: Whether to exclude the records of the last request. Default value is true. 
- **baseRequestId**: The ID of request for delta loading. Once it's set, only data with requestId larger than the value of this property will be retrieved. 

Overall, the extraction from SAP InfoProviders consists of two steps: 

1. **SAP BW Data Transfer Process (DTP)** 
   This step copies the data from an SAP BW InfoProvider to an SAP BW Open Hub table 

1. **Data copy**
   In this step, the Open Hub table is read by the connector 

![Delta extraction flow](<../../_media/delta_extraction_flow_d0b5fd.png>)

In the first step, a DTP is executed. Each execution creates a new SAP request ID. The request ID is stored in the Open Hub table and is then used by the connector to identify the delta. The two steps run asynchronously: the DTP is triggered by SAP, and the data copy is triggered through the service. 

By default, the service isn't reading the latest delta from the Open Hub table (option "exclude last request" is true). Hereby, the data in the service isn't 100% up to date with the data in the Open Hub table (the last delta is missing). In return, this procedure ensures that no rows get lost caused by the asynchronous extraction. It works fine even when the service is reading the Open Hub table while the DTP is still writing into the same table. 

You typically store the max copied request ID in the last run by the service in a staging data store (such as Azure Blob in above diagram). Therefore, the same request isn't read a second time by the service in the subsequent run. Meanwhile, note the data isn't automatically deleted from the Open Hub table.

For proper delta handling, it's not allowed to have request IDs from different DTPs in the same Open Hub table. Therefore, you must not create more than one DTP for each Open Hub Destination (OHD). When needing Full and Delta extraction from the same InfoProvider, you should create two OHDs for the same InfoProvider.
