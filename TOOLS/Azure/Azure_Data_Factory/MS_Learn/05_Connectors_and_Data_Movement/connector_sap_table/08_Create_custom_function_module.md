---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sap_table/08_Create_custom_function_module"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-table"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from an SAP table using Azure Data Factory or Azure Synapse Analytics - Create custom function module

[← Join SAP tables](<07_Join_SAP_tables.md>) · [overview ↑](<_index.md>) · section 8/8 of [Copy data from an SAP table using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to copy data from an SAP table to supported sink data stores by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-table](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For SAP table, currently we support [customRfcReadTableFunctionModule](#copy-activity-properties) property in the copy source, which allows you to leverage your own logic and process data.

As a quick guidance, here are some requirements to get started with the "Custom function module":

- Definition:

    ![Definition](<../../_media/custom_function_module_definition_79a044.png>) 

- Export data into one of the tables below:

    ![Export table 1](<../../_media/export_table_1_22eabb.png>) 

    ![Export table 2](<../../_media/export_table_2_e837ef.png>)
 
Below are illustrations of how SAP table connector works with custom function module:

1. Build connection with SAP server via SAP NCO.

1. Invoke "Custom function module" with the parameters set as below:

    - QUERY_TABLE: the table name you set in the SAP Table dataset; 
    - Delimiter: the delimiter you set in the SAP Table Source; 
    - ROWCOUNT/Option/Fields: the Rowcount/Aggregated Option/Fields you set in the Table source.

1. Get the result and parse the data in below ways:

    1. Parse the value in the Fields table to get the schemas.

        ![Parse values in Fields](<../../_media/parse_values_c0501a.png>)

    1. Get the values of the output table to see which table contains these values.

        ![Get values in output table](<../../_media/get_values_a7126e.png>)

    1. Get the values in the OUT_TABLE, parse the data and then write it into the sink.

## Data type mappings for an SAP table

When you're copying data from an SAP table, the following mappings are used from the SAP table data types to interim data types used within the service. To learn how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| SAP ABAP Type | Service interim data type |
|:--- |:--- |
| `C` (String) | `String` |
| `I` (Integer) | `Int32` |
| `F` (Float) | `Double` |
| `D` (Date) | `String` |
| `T` (Time) | `String` |
| `P` (BCD Packed, Currency, Decimal, Qty) | `Decimal` |
| `N` (Numeric) | `String` |
| `X` (Binary and Raw) | `String` |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Related content

For a list of the data stores supported as sources and sinks by the copy activity, see [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
