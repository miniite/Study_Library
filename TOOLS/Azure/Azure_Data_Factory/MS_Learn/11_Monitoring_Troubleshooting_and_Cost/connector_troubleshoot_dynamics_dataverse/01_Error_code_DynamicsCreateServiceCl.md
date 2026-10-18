---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_dynamics_dataverse/01_Error_code_DynamicsCreateServiceCl"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-dynamics-dataverse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the Dynamics 365, Dataverse (Common Data Service), and Dynamics CRM connectors in Azure Data Factory and Azure Synapse - Error code: DynamicsCreateServiceClientError

[← overview](<_index.md>) · [Error code: DynamicsFailedToConnect →](<02_Error_code_DynamicsFailedToConnect.md>) · section 1/3 of [Troubleshoot the Dynamics 365, Dataverse (Common Data Service), and Dynamics CRM connectors in Azure Data Factory and Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to troubleshoot issues with the Dynamics 365, Dataverse (Common Data Service), and Dynamics CRM connectors in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-dynamics-dataverse](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-dynamics-dataverse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `This is a transient issue on Dynamics server side. Try to rerun the pipeline.`

- **Cause**: The problem is a transient issue on the Dynamics server side.

- **Recommendation**:  Rerun the pipeline. If it fails again, try to reduce the parallelism. If the problem persists, contact Dynamics support.

## Missing columns when you import a schema or preview data

- **Symptoms**: Some columns are missing when you import a schema or preview data. Error message: `The valid structure information (column name and type) are required for Dynamics source.`

- **Cause**: This issue is by design, because Data Factory and Synapse pipelines are unable to show columns that contain no values in the first 10 records. Make sure that the columns you've added are in the correct format. 

- **Recommendation**: Manually add the columns in the mapping tab. For more information, see [Explicit mapping](<../../05_Connectors_and_Data_Movement/copy_activity_schema_and_type_mapping/01_Schema_mapping.md#explicit-mapping>).

## Error code: DynamicsMissingTargetForMultiTargetLookupField

- **Message**: `Cannot find the target column for multi-target lookup field: '%fieldName;'.`

- **Cause**: The target column doesn't exist in the source or in the column mapping.

- **Recommendation**:  
  1. Make sure that the source contains the target column. 
  2. Add the target column in the column mapping. Ensure that the sink column is in the format *{fieldName}@EntityReference*.

## Error code: DynamicsInvalidTargetForMultiTargetLookupField

- **Message**: `The provided target: '%targetName;' is not a valid target of field: '%fieldName;'. Valid targets are: '%validTargetNames;'`

- **Cause**: A wrong entity name is provided as target entity of a multi-target lookup field.

- **Recommendation**:  Provide a valid entity name for the multi-target lookup field.

## Error code: DynamicsInvalidTypeForMultiTargetLookupField

- **Message**: `The provided target type is not a valid string. Field: '%fieldName;'.`

- **Cause**: The value in the target column is not a string.

- **Recommendation**:  Provide a valid string in the multi-target lookup target column.

## Error code: DynamicsFailedToRequestServer

- **Message**: `The Dynamics server or the network is experiencing issues. Check network connectivity or check Dynamics server log for more details.`

- **Cause**: The Dynamics server is instable or inaccessible, or the network is experiencing issues.

- **Recommendation**:  For more details, check network connectivity or check the Dynamics server log. For further help, contact Dynamics support.
