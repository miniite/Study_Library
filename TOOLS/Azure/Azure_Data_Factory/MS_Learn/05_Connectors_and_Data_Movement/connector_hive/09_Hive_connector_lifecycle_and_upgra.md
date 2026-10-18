---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_hive/09_Hive_connector_lifecycle_and_upgra"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-hive"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data from Hive using Azure Data Factory - Hive connector lifecycle and upgrade

[← Data type mapping for Hive](<08_Data_type_mapping_for_Hive.md>) · [overview ↑](<_index.md>) · section 9/9 of [Copy and transform data from Hive using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to copy data from Hive to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-hive](https://learn.microsoft.com/en-us/azure/data-factory/connector-hive); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the release stage and change logs for different versions of the Hive connector:

| Version | Release stage | Change log |
| :----------- | :------- | :------- |
| Version 1.0 | Removed | Not applicable. |
| Version 2.0 | GA version available | • The self-hosted integration runtime version should be 5.54 or above.  <br><br>• `enableServerCertificateValidation` is supported. <br><br>• The default value of `enableSSL` is true. <br><br>• For WindowsAzureHDInsightService authentication type, the default value of `httpPath` is `/hive2`. <br><br>• DECIMAL is read as Decimal data type. <br><br>• TINYINT is read as SByte data type. <br><br>• TIMESTAMP is read as DateTimeOffset data type. <br><br>• `trustedCertPath`, `useSystemTrustStore`, `allowHostNameCNMismatch` and `allowSelfSignedServerCert` are not supported. <br><br>• Using ';' to separate multiple hosts (only when serviceDiscoveryMode is enabled) is not supported. <br><br>• HiveServer1 and HiveThriftServer are not supported for `ServerType`.  <br><br>• Username authentication type is not supported. SASL transport protocol only supports UsernameAndPassword authentication type. Binary transport protocol only supports Anonymous authentication type. <br><br>• `serviceDiscoveryMode`, `zooKeeperNameSpace` and `useNativeQuery` are not supported. |

### <a name="upgrade-the-hive-connector"></a> Upgrade the Hive connector from version 1.0 to version 2.0

1. In **Edit linked service** page, select version 2.0 and configure the linked service by referring to [Linked service properties version 2.0](#version-20).

2. The data type mapping for the Hive linked service version 2.0 is different from that for the version 1.0. To learn the latest data type mapping, see [Data type mapping for Hive](#data-type-mapping-for-hive).

3. Apply a self-hosted integration runtime with version 5.54 or above.

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
