---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_jira/04_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-jira"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Jira using Azure Data Factory or Synapse Analytics - Dataset properties

[← Linked service properties](<03_Linked_service_properties.md>) · [Copy activity properties →](<05_Copy_activity_properties.md>) · section 4/7 of [Copy data from Jira using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to copy data from Jira to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-jira](https://learn.microsoft.com/en-us/azure/data-factory/connector-jira); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of sections and properties available for defining datasets, see the [datasets](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>) article. This section provides a list of properties supported by Jira dataset.

To copy data from Jira, set the type property of the dataset to **JiraObject**. The following properties are supported:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property of the dataset must be set to: **JiraObject** | Yes |
| schema | Name of the schema. This property is only supported in version 2.0. | Yes |
| table | Name of the table. This property is only supported in version 2.0. | Yes |
| tableName | Name of the table. This property is only supported in version 1.0.| No (if "query" in activity source is specified) |

**Example**

```json
{
    "name": "JiraDataset",
    "properties": {
        "type": "JiraObject",
        "typeProperties": {},
        "schema": [],
        "linkedServiceName": {
            "referenceName": "<Jira linked service name>",
            "type": "LinkedServiceReference"
        }
    }
}
```

The connector version 2.0 supports the following Jira tables:

- AdvancedSettings
- AllAccessibleProjectTypes 
- AllApplicationRoles 
- AllAvailableDashboardGadgets 
- AllDashboards 
- AllFieldConfigurations 
- AllFieldConfigurationSchemes 
- AllIssueTypeSchemes 
- AllLabels 
- AllPermissions 
- AllPermissionSchemes 
- AllProjectCategories 
- AllProjectRoles 
- AllProjectTypes 
- AllUserDataClassificationLevels 
- AllUsers 
- AllUsersDefault 
- AllWorkflowSchemes 
- ApplicationProperty 
- ApproximateLicenseCount 
- AttachmentMeta 
- AutoComplete 
- AvailableTimeTrackingImplementations 
- Banner 
- BulkGetGroups 
- Configuration 
- CurrentUser 
- DashboardsPaginated 
- DefaultEditor 
- DefaultShareScope 
- Events 
- FavouriteFilters 
- FieldAutoCompleteForQueryString 
- FieldConfigurationSchemeMappings 
- Fields 
- FieldsPaginated 
- FiltersPaginated 
- FindComponentsForProjects 
- FindGroups 
- IdsOfWorklogsDeletedSince 
- IdsOfWorklogsModifiedSince 
- IssueAllTypes 
- IssueLimitReport 
- IssueLinkTypes 
- IssueNavigatorDefaultColumns 
- IssuePickerResource 
- IssueSecuritySchemes 
- IssueTypeSchemesMapping 
- IssueTypeScreenSchemeMappings 
- IssueTypeScreenSchemes 
- License 
- Locale 
- MyFilters 
- NotificationSchemes 
- NotificationSchemeToProjectMappings 
- Plans 
- PrioritySchemes 
- Recent 
- Screens 
- ScreenSchemes 
- Search 
- SearchProjects 
- SearchProjectsUsingSecuritySchemes 
- SearchResolutions 
- SearchSecuritySchemes 
- SearchWorkflows 
- SecurityLevelMembers 
- SecurityLevels 
- SelectedTimeTrackingImplementation 
- ServerInfo 
- SharedTimeTrackingConfiguration 
- StatusCategories 
- Statuses 
- TrashedFieldsPaginated 
- UserDefaultColumns
