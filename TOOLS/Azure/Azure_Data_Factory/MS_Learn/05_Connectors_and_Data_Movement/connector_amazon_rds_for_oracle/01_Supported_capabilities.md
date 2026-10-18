---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_amazon_rds_for_oracle/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Amazon RDS for Oracle by using Azure Data Factory or Azure Synapse Analytics - Supported capabilities

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/10 of [Copy data from Amazon RDS for Oracle by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to copy data from Amazon RDS for Oracle to supported sink stores, using Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle](https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Amazon RDS for Oracle connector is supported for the following capabilities:

| Supported capabilities|IR |
|---------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/-)|&#9312; &#9313;|
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

 For a list of data stores that are supported as sources or sinks by the copy activity, see the [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>) table.

Specifically, this Amazon RDS for Oracle connector supports:

- The following versions of an Amazon RDS for Oracle database for version 2.0:
    - Amazon RDS for Oracle 19c and higher
    - Amazon RDS for Oracle 18c and higher
    - Amazon RDS for Oracle 12c and higher
    - Amazon RDS for Oracle 11g and higher
- The following versions of an Amazon RDS for Oracle database for version 1.0:
    - Amazon RDS for Oracle 19c R1 (19.1) and higher
    - Amazon RDS for Oracle 18c R1 (18.1) and higher
    - Amazon RDS for Oracle 12c R1 (12.1) and higher
    - Amazon RDS for Oracle 11g R1 (11.1) and higher
- Parallel copying from an Amazon RDS for Oracle source. See the [Parallel copy from Amazon RDS for Oracle](#parallel-copy-from-amazon-rds-for-oracle) section for details.

> [!Note]
> Amazon RDS for Oracle proxy server isn't supported.
