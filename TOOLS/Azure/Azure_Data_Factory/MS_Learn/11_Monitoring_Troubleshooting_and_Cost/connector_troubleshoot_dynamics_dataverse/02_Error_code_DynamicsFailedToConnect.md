---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_dynamics_dataverse/02_Error_code_DynamicsFailedToConnect"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-dynamics-dataverse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the Dynamics 365, Dataverse (Common Data Service), and Dynamics CRM connectors in Azure Data Factory and Azure Synapse - Error code: DynamicsFailedToConnect

[← Error code: DynamicsCreateServiceClientError](<01_Error_code_DynamicsCreateServiceCl.md>) · [Related content →](<03_Related_content.md>) · section 2/3 of [Troubleshoot the Dynamics 365, Dataverse (Common Data Service), and Dynamics CRM connectors in Azure Data Factory and Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to troubleshoot issues with the Dynamics 365, Dataverse (Common Data Service), and Dynamics CRM connectors in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-dynamics-dataverse](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-dynamics-dataverse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `Failed to connect to Dynamics: %message;` 
 
 - **Causes and recommendations**: Different causes may lead to this error. Check below list for possible cause analysis and related recommendation.

    | Cause analysis                                               | Recommendation                                               |
    | :----------------------------------------------------------- | :----------------------------------------------------------- |
    | You're seeing `ERROR REQUESTING ORGS FROM THE DISCOVERY SERVERFCB 'EnableRegionalDisco' is disabled.` or otherwise `Unable to Login to Dynamics CRM, message:ERROR REQUESTING Token FROM THE Authentication context - USER intervention required but not permitted by prompt behavior AADSTS50079: Due to a configuration change made by your administrator, or because you moved to a new location, you must enroll in multi-factor authentication to access '00000007-0000-0000-c000-000000000000'` If your use case meets **all** of the following three conditions: <li>You're connecting to Dynamics 365, Common Data Service, or Dynamics CRM.</li><li>You're using Office365 Authentication.</li><li>Your tenant and user is configured in Microsoft Entra ID for [conditional access](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/conditional-access/overview) and/or multifactor authentication is required (see this [link](https://learn.microsoft.com/en-us/powerapps/developer/data-platform/authenticate-office365-deprecation) to Dataverse doc).</li>  Under these circumstances, the connection used to succeed before 6/8/2021. Starting 6/9/2021, connection will start to fail because of the deprecation of regional Discovery Service (see this [link](https://learn.microsoft.com/en-us/power-platform/important-changes-coming#regional-discovery-service-is-deprecated)).| If your tenant and user is configured in Microsoft Entra ID for [conditional access](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/conditional-access/overview) and/or multifactor authentication is required, you must use 'Microsoft Entra service principal' to authenticate after 6/8/2021. Refer this [link](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/02_Prerequisites.md#prerequisites>) for detailed steps.|
    |If you see `Office 365 auth with OAuth failed` in the error message, it means that your server might have some configurations not compatible with OAuth.| <li>Contact Dynamics support team with the detailed error message for help.</li><li>Use the service principal authentication, and you can refer to this article: [Example: Dynamics online using Microsoft Entra service principal and certificate authentication](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/_index.md>).</li>
    |If you see `Unable to retrieve authentication parameters from the serviceUri` in the error message, it means that either you input the wrong Dynamics service URL or proxy/firewall to intercept the traffic. |<li>Make sure you have put the correct service URI in the linked service.</li><li>If you use the Self Hosted IR, make sure that the firewall/proxy doesn't intercept the requests to the Dynamics server.</li> |
    |If you see `An unsecured or incorrectly secured fault was received from the other party` in the error message, it means that unexpected responses were gotten from the server side.  | <li>Make sure your username and password are correct if you use the Office 365 authentication. </li><li> Make sure you have input the correct service URI.</li><li>If you use regional CRM URL (URL has a number after 'crm'), make sure you use the correct regional identifier.</li><li>Contact the Dynamics support team for help.</li>|
    |If you see `No Organizations Found` in the error message, it means that either your organization name is wrong or you used a wrong CRM region identifier in the service URL.|<li>Make sure you have input the correct service URI.</li><li>If you use the regional CRM URL (URL has a number after 'crm'), make sure that you use the correct regional identifier.</li><li>Contact the Dynamics support team for help.</li>|
    | If you see `401 Unauthorized` and Microsoft Entra related error message, it means that there's an issue with the service principal. |Follow the guidance in the error message to fix the service principal issue. |
   |For other errors, usually the issue is on the server side. |Use [XrmToolBox](https://www.xrmtoolbox.com/) to make connection. If the error persists, contact the Dynamics support team for help. |

## Error code: DynamicsOperationFailed

- **Message**: `Dynamics operation failed with error code: %code;, error message: %message;.` 

- **Cause**: The operation failed on the server side. 

- **Recommendation**:  Extract the error code of the dynamics operation from the error message: `Dynamics operation failed with error code: {code}`, and refer to the article [Web service error codes](https://learn.microsoft.com/en-us/powerapps/developer/data-platform/org-service/web-service-error-codes) for more detailed information. You can contact the Dynamics support team if necessary.

## Error code: DynamicsInvalidFetchXml

- **Message**: `The Fetch Xml query specified is invalid.` 

- **Cause**:  There's an error existed in the fetch XML.  

- **Recommendation**:  Fix the error in the fetch XML.

## Error code: DynamicsMissingKeyColumns

- **Message**: `Input DataSet must contain keycolumn(s) in Upsert/Update scenario. Missing key column(s): %column;`
 
- **Cause**: The source data doesn't contain the key column for the sink entity. 

- **Recommendation**:  Confirm that key columns are in the source data or map a source column to the key column on the sink entity.

## Error code: DynamicsPrimaryKeyMustBeGuid

- **Message**: `The primary key attribute '%attribute;' must be of type guid.` 
 
- **Cause**: The type of the primary key column isn't 'Guid'. 
 
- **Recommendation**:  Make sure that the primary key column in the source data is of 'Guid' type.

## Error code: DynamicsAlternateKeyNotFound

- **Message**: `Cannot retrieve key information of alternate key '%key;' for entity '%entity;'.` 
 
- **Cause**: The provided alternate key doesn't exist, which could be caused by wrong key names or insufficient permissions. 
 
- **Recommendation**: <br/> 
    - Fix typos in the key name.<br/> 
    - Make sure that you have sufficient permissions on the entity.

## Error code: DynamicsInvalidSchemaDefinition

- **Message**: `The valid structure information (column name and type) are required for Dynamics source.` 
 
- **Cause**: Sink columns in the column mapping miss the 'type' property. 
 
- **Recommendation**: You can add the 'type' property to those columns in the column mapping by using JSON editor on the portal.

## Error code: UserErrorUnsupportedAttributeType

- **Message**: `The attribute type 'Lookup' of field %attributeName; is not supported` 
 
- **Cause**: When loading data to Dynamics sink, Azure Data Factory imposes validation on lookup attribute's metadata. However, there's the known issue of certain Dynamics entities not having valid lookup attribute metadata that holds a list of targets, which would fail the validation.

- **Recommendation**: Contact Dynamics support team to mitigate the issue.

## The copy activity from the Dynamics 365 reads more rows than the actual number

- **Symptoms**: The copy activity from the Dynamics 365 reads more rows than the actual number.

- **Cause**: The Dynamics 365 server always indicates more available records. 

- **Recommendation**: Use **XrmToolBox** to test the FetchXML with paging. **XrmToolBox** with some installed tools can get records count. For more information, see [XrmToolBox](https://www.xrmtoolbox.com/).

## Cannot access virtual columns from Dynamics sources in the copy activity

- **Symptoms**: You cannot access virtual columns from Dynamics sources in the copy activity.

- **Cause**: The virtual column is not supported now. 

- **Recommendation**: For the Option Set value, follow the options below to get it:
  - You can link the StringMap entity to your target entity and get the associated values.

## The parallel copy in a Dynamics CRM data store

- **Symptoms**: You don't know if it is possible to configure the parallel copy in a Dynamics CRM data store, and you also don't know the range of values that can be set in the "Degree of copy parallelism" section.

- **Recommendation**: The parallel copy controls parallelism, and the "Degree of copy parallelism" section can be set to non-zero value. Large number may cause throttling on dynamics server side, which may reduce the throughput, but now the throttling is handled by taking the public SDK.

  ![Diagram of Degree of copy parallelism section.](<../../_media/degree_of_copy_parallelism_section_83870f.png>)

## Dynamics type conversion

- **Symptoms**: You try to convert the GUID to a string in the Dynamics source, but you encounter an error.

- **Cause**: When Dynamics is used as the source, the type conversion is not supported.

- **Recommendation**: Enable the staging and retry.
