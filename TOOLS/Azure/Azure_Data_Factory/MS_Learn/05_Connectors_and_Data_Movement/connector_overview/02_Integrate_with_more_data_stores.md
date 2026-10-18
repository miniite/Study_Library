---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_overview/02_Integrate_with_more_data_stores"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory and Azure Synapse Analytics connector overview - Integrate with more data stores

[← Supported data stores](<01_Supported_data_stores.md>) · [Support TLS 1.3 →](<03_Support_TLS_1_3.md>) · section 2/3 of [Azure Data Factory and Azure Synapse Analytics connector overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn the supported connectors in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-overview](https://learn.microsoft.com/en-us/azure/data-factory/connector-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory and Synapse pipelines can reach broader set of data stores than the list mentioned above. If you need to move data to/from a data store that isn't in the service built-in connector list, here are some extensible options:
- For database and data warehouse, usually you can find a corresponding ODBC driver, with which you can use [generic ODBC connector](<../connector_odbc/_index.md>).
- For SaaS applications:
    - If it provides RESTful APIs, you can use [generic REST connector](<../connector_rest/_index.md>).
    - If it has OData feed, you can use [generic OData connector](<../connector_odata/_index.md>).
    - If it provides SOAP APIs, you can use [generic HTTP connector](<../connector_http/_index.md>).
    - If it has ODBC driver, you can use [generic ODBC connector](<../connector_odbc/_index.md>).
- For others, check if you can load data to or expose data as any supported data stores, for example, Azure Blob/File/FTP/SFTP/etc, then let the service pick up from there. You can invoke custom data loading mechanism via [Azure Function](<../../07_Mapping_Data_Flows_and_Transforms/control_flow_azure_function_activity/_index.md>), [Custom activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity), [Databricks](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_databricks_notebook.md>)/[HDInsight](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_hadoop_hive.md>), [Web activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_web_activity/_index.md>), etc.

## Supported file formats

The following file formats are supported. Refer to each article for format-based settings.

- [Avro format](<../format_avro/_index.md>)
- [Binary format](<../format_binary/_index.md>)
- [Common Data Model format](<../format_common_data_model.md>)
- [Delimited text format](<../format_delimited_text/_index.md>)
- [Delta format](<../format_delta.md>)
- [Excel format](<../format_excel/_index.md>)
- [Iceberg format](<../format_iceberg.md>)
- [JSON format](<../format_json/_index.md>)
- [ORC format](<../format_orc/_index.md>)
- [Parquet format](<../format_parquet/_index.md>)
- [XML format](<../format_xml/_index.md>)
