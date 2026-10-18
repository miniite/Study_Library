---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_oracle/08_Data_type_mapping_for_Oracle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from and to Oracle by using Azure Data Factory or Azure Synapse Analytics - Data type mapping for Oracle

[← Parallel copy from Oracle](<07_Parallel_copy_from_Oracle.md>) · [Upgrade the Oracle connector →](<09_Upgrade_the_Oracle_connector.md>) · section 8/10 of [Copy data from and to Oracle by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how to copy data from supported source stores to an Oracle database, or from Oracle to supported sink stores, using Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle](https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from and to Oracle, the following interim data type mappings are used within the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Oracle data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| BFILE |Byte[] | Byte[] |
| BINARY_FLOAT | Single | Single |
| BINARY_DOUBLE | Double | Double |
| BLOB |Byte[] | Byte[] |
| CHAR |String |String |
| CLOB |String |String |
| DATE |DateTime |DateTime |
| FLOAT (P < 16)  | Double | Double |
| FLOAT (P >= 16)  | Decimal | Double |
| INTERVAL YEAR TO MONTH |Int64 |String |
| INTERVAL DAY TO SECOND |TimeSpan |String |
| LONG |String |String |
| LONG RAW |Byte[] |Byte[] |
| NCHAR |String |String |
| NCLOB |String |String |
| NUMBER (p,s) |Int16, Int32, Int64, Single, Double, Decimal |Decimal, String (if p > 28) |
| NUMBER without precision and scale | Decimal (256,130)  |Double |
| NVARCHAR2 |String |String |
| RAW |Byte[] |Byte[] |
| TIMESTAMP |DateTime |DateTime |
| TIMESTAMP WITH LOCAL TIME ZONE |DateTime |DateTime |
| TIMESTAMP WITH TIME ZONE |DateTimeOffset |DateTime |
| VARCHAR2 |String |String |
| XMLTYPE |String |String |

NUMBER(p,s) is mapped to the appropriate version 2.0 interim service data type depending on the precision (p) and scale (s):

| Interim service data type | Condition                                                                                                    |
|:--------------------------|:----------------------------------------------------------------------------------------------------------------|
| Int16                    | scale <= 0 AND (precision - scale) < 5                                                                         |
| Int32                    | scale <= 0 AND 5 <= (precision - scale) < 10                                                                   |
| Int64                    | scale <= 0 AND 10 <= (precision - scale) < 19                                                                  |
| Single                   | precision < 8 AND ((scale <= 0 AND (precision - scale) <= 38) OR (scale &gt; 0 AND scale <= 44))                  |
| Decimal                  | precision &gt;= 16 
| Double                   | If none of the above conditions are met.                                                                       |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
