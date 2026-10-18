---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_snowflake/09_Snowflake_connector_lifecycle_and"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Snowflake V2 using Azure Data Factory or Azure Synapse Analytics - Snowflake connector lifecycle and upgrade

[← Data type mapping for Snowflake V2](<08_Data_type_mapping_for_Snowflake_V2.md>) · [overview ↑](<_index.md>) · section 9/9 of [Copy and transform data in Snowflake V2 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to copy and transform data in Snowflake V2 using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake](https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the release stage and change logs for different versions of the Snowflake connector:

| Version  | Release stage | Change log |  
| :----------- | :------- |:------- |
| Snowflake V1 | Removed | Not applicable. |
| Snowflake V2 (version 1.0) | GA version available | • Add support for Key pair authentication. <br><br>• Add support for `storageIntegration` in Copy activity. <br><br>• The `accountIdentifier`, `warehouse`, `database`, `schema` and `role` properties are used to establish a connection instead of `connectionstring` property.<br><br>• Add support for Decimal in Lookup activity. The NUMBER type, as defined in Snowflake, will be displayed as a string in Lookup activity. If you want to convert it to numeric type in V2, you can use the pipeline parameter with [int function](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>) or [float function](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>). For example, `int(activity('lookup').output.firstRow.VALUE)`, `float(activity('lookup').output.firstRow.VALUE)`<br><br>• timestamp data type in Snowflake is read as DateTimeOffset data type in Lookup and Script activity. If you still need to use the Datetime value as a parameter in your pipeline after upgrading to V2, you can convert DateTimeOffset type to DateTime type by using [formatDateTime function](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>) (recommended) or [concat function](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>). For example: `formatDateTime(activity('lookup').output.firstRow.DATETIMETYPE)`, `concat(substring(activity('lookup').output.firstRow.DATETIMETYPE, 0, 19), 'Z')` <br><br>• NUMBER (p,0) is read as Decimal data type.<br><br>• TIMESTAMP_LTZ, TIMESTAMP_NTZ and TIMESTAMP_TZ is read as DateTimeOffset data type.<br><br>• Script parameters are not supported in Script activity. As an alternative, utilize dynamic expressions for script parameters. For more information, see [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>).<br><br>• Multiple SQL statements execution in Script activity is not supported. |  
| Snowflake V2 (version 1.1) | GA version available | • Add support for script parameters.<br><br>• Add support for multiple statement execution in Script activity. <br><br>• Add `treatDecimalAsString` property in Lookup and Script activity. <br><br>• Add additional connection property `UseUtcTimestamps`.|  

### <a name="upgrade-the-snowflake-linked-service"></a> Upgrade the Snowflake connector from V1 to V2

To upgrade the Snowflake connector from V1 to V2, you can do a side-by-side upgrade, or an in-place upgrade.

#### Side-by-side upgrade

To perform a side-by-side upgrade, complete the following steps:

1. Create a new Snowflake linked service and configure it by referring to the V2 linked service properties.  
1. Create a dataset based on the newly created Snowflake linked service.
1. Replace the new linked service and dataset with the existing ones in the pipelines that targets the V1 objects. 

#### In-place upgrade

To perform an in-place upgrade, you need to edit the existing linked service payload and update dataset to use the new linked service.

1. Update the type from **Snowflake** to **SnowflakeV2**.
1. Modify the linked service payload from its V1 format to V2. You can either fill in each field from the user interface after changing the type mentioned above, or update the payload directly through the JSON Editor. Refer to the [Linked service properties](#linked-service-properties) section in this article for the supported connection properties. The following examples show the differences in payload for the V1 and V2 Snowflake linked services:

   **Snowflake V1 linked service JSON payload:**
   ```json
     {
        "name": "Snowflake1",
        "type": "Microsoft.DataFactory/factories/linkedservices",
        "properties": {
            "annotations": [],
            "type": "Snowflake",
            "typeProperties": {
                "authenticationType": "Basic",
                "connectionString": "jdbc:snowflake://<fake_account>.snowflakecomputing.com/?user=FAKE_USER&db=FAKE_DB&warehouse=FAKE_DW&schema=PUBLIC",
                "encryptedCredential": "<your_encrypted_credential_value>"
            },
            "connectVia": {
                "referenceName": "AzureIntegrationRuntime",
                "type": "IntegrationRuntimeReference"
            }
        }
    }
   ```

   **Snowflake V2 linked service JSON payload:**
   ```json
    {
        "name": "Snowflake2",
        "type": "Microsoft.DataFactory/factories/linkedservices",
        "properties": {
            "parameters": {
                "schema": {
                    "type": "string",
                    "defaultValue": "PUBLIC"
                }
            },
            "annotations": [],
            "type": "SnowflakeV2",
            "typeProperties": {
                "authenticationType": "Basic",
                "accountIdentifier": "<FAKE_Account>",
                "user": "FAKE_USER",
                "database": "FAKE_DB",
                "warehouse": "FAKE_DW",
                "encryptedCredential": "<placeholder>"
            },
            "connectVia": {
                "referenceName": "AutoResolveIntegrationRuntime",
                "type": "IntegrationRuntimeReference"
            }
        }
    }
   ```

1. Update dataset to use the new linked service. You can either create a new dataset based on the newly created linked service, or update an existing dataset's type property from **SnowflakeTable** to **SnowflakeV2Table**.

>**Note**
>When transitioning linked services, the override template parameter section might only display database properties. You can resolve this by manually editing the parameters. After that the **Override template parameters** section will show the connection strings.

### Upgrade the Snowflake V2 connector from version 1.0 to version 1.1

In **Edit linked service** page, select 1.1 for version. For more information, see [Linked service properties](#linked-service-properties).

## Related content

For a list of data stores supported as sources and sinks by Copy activity, see [supported data stores and formats](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
