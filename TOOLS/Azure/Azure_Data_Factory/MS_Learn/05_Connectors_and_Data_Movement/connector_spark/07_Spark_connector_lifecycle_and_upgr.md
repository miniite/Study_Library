---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_spark/07_Spark_connector_lifecycle_and_upgr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-spark"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Spark using Azure Data Factory or Synapse Analytics - Spark connector lifecycle and upgrade

[← Data type mapping for Spark](<06_Data_type_mapping_for_Spark.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data from Spark using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to copy data from Spark to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-spark](https://learn.microsoft.com/en-us/azure/data-factory/connector-spark); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the release stage and change logs for different versions of the Spark connector:

| Version | Release stage | Change log |
| :----------- | :------- | :------- |
| Version 1.0 | Removed | Not applicable. |
| Version 2.0 | GA version available |  • `enableServerCertificateValidation` is supported. <br><br>• The default value of `enableSSL` is true.  <br><br>• For WindowsAzureHDInsightService authentication type, the default value of `httpPath` is `/sparkhive2`.<br><br>• DecimalType is read as Decimal data type. <br><br>• TimestampType is read as DateTimeOffset data type. <br><br>•  YearMonthIntervalType, DayTimeIntervalType are read as String data type. <br><br>• `trustedCertPath`, `useSystemTrustStore`, `allowHostNameCNMismatch` and `allowSelfSignedServerCert` are not supported. <br><br>• SharkServer and SharkServer2 are not supported for `serverType`. <br><br>• Binary and SASL are not supported for `thriftTransportProtocl`. <br><br>• Username authentication type is not supported. |

### <a name="upgrade-the-spark-connector"></a> Upgrade the Spark connector from version 1.0 to version 2.0

1. In **Edit linked service** page, select 2.0 for version and configure the linked service by referring to [Linked service properties version 2.0](#version-20).

1. The data type mapping for the Spark linked service version 2.0 is different from that for the version 1.0. To learn the latest data type mapping, see [Data type mapping for Spark](#data-type-mapping-for-spark).

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
