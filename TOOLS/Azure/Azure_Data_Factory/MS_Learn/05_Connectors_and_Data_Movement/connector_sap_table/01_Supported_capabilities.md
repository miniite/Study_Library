---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sap_table/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-table"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from an SAP table using Azure Data Factory or Azure Synapse Analytics - Supported capabilities

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/8 of [Copy data from an SAP table using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to copy data from an SAP table to supported sink data stores by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-table](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This SAP table connector is supported for the following capabilities:

| Supported capabilities|IR |
|---------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/-)|&#9313;|
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9313;|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

For a list of the data stores that are supported as sources or sinks by the copy activity, see the [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>) table.

Specifically, this SAP table connector supports:

- Copying data from an SAP table in:

  - SAP ERP Central Component (SAP ECC) version 7.01 or later (in a recent SAP Support Package Stack released after 2015).
  - SAP Business Warehouse (SAP BW) version 7.01 or later (in a recent SAP Support Package Stack released after 2015).
  - SAP S/4HANA.
  - Other products in SAP Business Suite version 7.01 or later (in a recent SAP Support Package Stack released after 2015).

- Copying data from both an SAP transparent table, a pooled table, a clustered table, and a view.
- Copying data by using basic authentication or Secure Network Communications (SNC), if SNC is configured.
- Connecting to an SAP application server or SAP message server.
- Retrieving data via default or custom RFC.

For more information about SNC, see [Getting started with SAP SNC for RFC integrations - SAP blog](https://community.sap.com/t5/enterprise-resource-planning-blogs-by-members/getting-started-with-sap-snc-for-rfc-integrations/ba-p/13983462).

The version 7.01 or later refers to SAP NetWeaver version instead of SAP ECC version. For example, SAP ECC 6.0 EHP 7 in general has NetWeaver version >=7.4. In case you are unsure about your environment, here are the steps to confirm the version from your SAP system:

1. Use SAP GUI to connect to the SAP System. 
2. Go to **System** -> **Status**. 
3. Check the release of the SAP_BASIS, ensure it is equal to or larger than 701.  
      ![Check SAP_BASIS](<../../_media/sap_basis_72e666.png>)
