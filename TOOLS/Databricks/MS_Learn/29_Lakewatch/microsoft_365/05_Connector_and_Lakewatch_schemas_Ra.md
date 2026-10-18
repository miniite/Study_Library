---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/microsoft_365/05_Connector_and_Lakewatch_schemas_Ra"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft 365 audit logs - Connector and Lakewatch schemas - Raw connector table schemas

[← Connector and Lakewatch schemas - Lakewatch-managed columns](<04_Connector_and_Lakewatch_schemas_La.md>) · [Connector and Lakewatch schemas - Parser observables →](<06_Connector_and_Lakewatch_schemas_Pa.md>) · section 5/7 of [Microsoft 365 audit logs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Lakewatch provides an API connector to ingest audit logs from Microsoft 365.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following schemas combine the Microsoft 365 event fields with `lw_id` and `time`.

---

#### audit\_azure\_active\_directory

Captures Azure Active Directory audit events including user sign-ins, app access, and directory changes. For more information about the schema, refer to [Microsoft 365 Management API docs](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema).

Schema

| Field | Data type |
| --- | --- |
| lw\_id | string |
| time | timestamp |
| Id | string |
| RecordType | integer |
| CreationTime | timestamp |
| Operation | string |
| OrganizationId | string |
| UserType | integer |
| UserKey | string |
| Workload | string |
| Version | integer |
| ResultStatus | string |
| ObjectId | string |
| UserId | string |
| ClientIP | string |
| Scope | string |
| AppAccessContext | struct |
| AppAccessContext.AADSessionId | string |
| AppAccessContext.APIId | string |
| AppAccessContext.ClientAppId | string |
| AppAccessContext.ClientAppName | string |
| AppAccessContext.CorrelationId | string |
| AzureActiveDirectoryEventType | integer |
| ExtendedProperties | array<struct> |
| ExtendedProperties.Name | string |
| ExtendedProperties.Value | string |
| ModifiedProperties | array<map<string, variant>> |
| DeviceProperties | array<struct> |
| DeviceProperties.Name | string |
| DeviceProperties.Value | string |
| Application | string |
| Client | string |
| LoginStatus | integer |
| UserDomain | string |
| Actor | array<struct> |
| Actor.ID | string |
| Actor.Type | integer |
| ActorContextId | string |
| ActorIpAddress | string |
| InterSystemsId | string |
| IntraSystemId | string |
| SupportTicketId | string |
| Target | array<struct> |
| Target.ID | string |
| Target.Type | integer |
| TargetContextId | string |
| ApplicationId | string |
| ErrorNumber | string |
| LogonError | string |

---

#### audit\_exchange

Captures Exchange mailbox audit events including email access, folder operations, and item movements. For more information about the schema, refer to [Microsoft 365 Management API docs](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema).

Schema

| Field | Data type |
| --- | --- |
| lw\_id | string |
| time | timestamp |
| Id | string |
| RecordType | integer |
| CreationTime | timestamp |
| Operation | string |
| OrganizationId | string |
| UserType | integer |
| UserKey | string |
| Workload | string |
| Version | integer |
| ResultStatus | string |
| ObjectId | string |
| UserId | string |
| ClientIP | string |
| Scope | string |
| AppAccessContext | struct |
| AppAccessContext.AADSessionId | string |
| AppAccessContext.APIId | string |
| AppAccessContext.ClientAppId | string |
| AppAccessContext.ClientAppName | string |
| AppAccessContext.CorrelationId | string |
| ModifiedObjectResolvedName | string |
| Parameters | array<struct> |
| Parameters.Name | string |
| Parameters.Value | string |
| ModifiedProperties | array<map<string, variant>> |
| ExternalAccess | boolean |
| OriginatingServer | string |
| OrganizationName | string |
| LogonType | integer |
| InternalLogonType | integer |
| MailboxGuid | string |
| MailboxOwnerUPN | string |
| MailboxOwnerSid | string |
| MailboxOwnerMasterAccountSid | string |
| LogonUserSid | string |
| LogonUserDisplayName | string |
| ClientInfoString | string |
| ClientIPAddress | string |
| ClientMachineName | string |
| ClientProcessName | string |
| ClientVersion | string |
| Folder | struct |
| Folder.Id | string |
| Folder.Path | string |
| Folder.FolderItems | array<struct> |
| Folder.FolderItems.Id | string |
| Folder.FolderItems.ImmutableId | string |
| Folder.FolderItems.InternetMessageId | string |
| Folder.FolderItems.CreationTime | timestamp |
| Folder.FolderItems.Subject | string |
| Folder.FolderItems.SizeInBytes | long |
| Folder.FolderItems.Sensitivity | string |
| Folder.FolderItems.ClientRequestId | string |
| Folder.FolderItems.Teams | variant |
| CrossMailboxOperations | boolean |
| DestMailboxId | string |
| DestMailboxOwnerUPN | string |
| DestMailboxOwnerSid | string |
| DestMailboxOwnerMasterAccountSid | string |
| DestFolder | struct |
| DestFolder.Id | string |
| DestFolder.Path | string |
| DestFolder.FolderItems | array<struct> |
| DestFolder.FolderItems.Id | string |
| DestFolder.FolderItems.ImmutableId | string |
| DestFolder.FolderItems.InternetMessageId | string |
| DestFolder.FolderItems.CreationTime | timestamp |
| DestFolder.FolderItems.Subject | string |
| DestFolder.FolderItems.SizeInBytes | long |
| DestFolder.FolderItems.Sensitivity | string |
| DestFolder.FolderItems.ClientRequestId | string |
| DestFolder.FolderItems.Teams | variant |
| Folders | array<struct> |
| Folders.Id | string |
| Folders.Path | string |
| Folders.FolderItems | array<struct> |
| Folders.FolderItems.Id | string |
| Folders.FolderItems.ImmutableId | string |
| Folders.FolderItems.InternetMessageId | string |
| Folders.FolderItems.CreationTime | timestamp |
| Folders.FolderItems.Subject | string |
| Folders.FolderItems.SizeInBytes | long |
| Folders.FolderItems.Sensitivity | string |
| Folders.FolderItems.ClientRequestId | string |
| Folders.FolderItems.Teams | variant |
| AffectedItems | array<struct> |
| AffectedItems.Id | string |
| AffectedItems.Subject | string |
| AffectedItems.ParentFolder | struct |
| AffectedItems.ParentFolder.Id | string |
| AffectedItems.ParentFolder.Path | string |
| AffectedItems.ParentFolder.FolderItems | array<struct> |
| AffectedItems.ParentFolder.FolderItems.Id | string |
| AffectedItems.ParentFolder.FolderItems.ImmutableId | string |
| AffectedItems.ParentFolder.FolderItems.InternetMessageId | string |
| AffectedItems.ParentFolder.FolderItems.CreationTime | timestamp |
| AffectedItems.ParentFolder.FolderItems.Subject | string |
| AffectedItems.ParentFolder.FolderItems.SizeInBytes | long |
| AffectedItems.ParentFolder.FolderItems.Sensitivity | string |
| AffectedItems.ParentFolder.FolderItems.ClientRequestId | string |
| AffectedItems.ParentFolder.FolderItems.Teams | variant |
| AffectedItems.Attachments | string |
| Item | struct |
| Item.Id | string |
| Item.Subject | string |
| Item.ParentFolder | struct |
| Item.ParentFolder.Id | string |
| Item.ParentFolder.Path | string |
| Item.ParentFolder.FolderItems | array<struct> |
| Item.ParentFolder.FolderItems.Id | string |
| Item.ParentFolder.FolderItems.ImmutableId | string |
| Item.ParentFolder.FolderItems.InternetMessageId | string |
| Item.ParentFolder.FolderItems.CreationTime | timestamp |
| Item.ParentFolder.FolderItems.Subject | string |
| Item.ParentFolder.FolderItems.SizeInBytes | long |
| Item.ParentFolder.FolderItems.Sensitivity | string |
| Item.ParentFolder.FolderItems.ClientRequestId | string |
| Item.ParentFolder.FolderItems.Teams | variant |
| Item.Attachments | string |
| SendAsUserSmtp | string |
| SendAsUserMailboxGuid | string |
| SendOnBehalfOfUserSmtp | string |
| SendOnBehalfOfUserMailboxGuid | string |

---

#### audit\_sharepoint

Captures SharePoint audit events including file access, list operations, and sharing activities. For more information on the schema, refer to [Microsoft 365 API documentation](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema).

Schema

| Field | Data type |
| --- | --- |
| lw\_id | string |
| time | timestamp |
| Id | string |
| RecordType | integer |
| CreationTime | timestamp |
| Operation | string |
| OrganizationId | string |
| UserType | integer |
| UserKey | string |
| Workload | string |
| Version | integer |
| ResultStatus | string |
| ObjectId | string |
| UserId | string |
| ClientIP | string |
| Scope | string |
| AppAccessContext | struct |
| AppAccessContext.AADSessionId | string |
| AppAccessContext.APIId | string |
| AppAccessContext.ClientAppId | string |
| AppAccessContext.ClientAppName | string |
| AppAccessContext.CorrelationId | string |
| Site | string |
| ItemType | string |
| EventSource | string |
| SourceName | string |
| UserAgent | string |
| MachineDomainInfo | string |
| MachineId | string |
| ListItemUniqueId | string |
| ListId | string |
| ApplicationId | string |
| ApplicationDisplayName | string |
| IsWorkflow | boolean |
| SiteUrl | string |
| SourceRelativeUrl | string |
| SourceFileName | string |
| SourceFileExtension | string |
| DestinationRelativeUrl | string |
| DestinationFileName | string |
| DestinationFileExtension | string |
| UserSharedWith | string |
| SharingType | string |
| SourceLabel | string |
| DestinationLabel | string |
| SensitivityLabelOwnerEmail | string |
| SensitivityLabelId | string |
| ListTitle | string |
| ListName | string |
| ListUrl | string |
| ListBaseType | string |
| ListBaseTemplateType | string |
| IsHiddenList | boolean |
| IsDocLib | boolean |
| TargetUserOrGroupName | string |
| TargetUserOrGroupType | string |
| UniqueSharingId | string |
| CustomEvent | string |
| EventData | string |
| ModifiedProperties | array<map<string, variant>> |

---

#### audit\_general

Captures miscellaneous M365 audit events not covered by other workload-specific schemas, with a flexible variant payload. For more information on schema, refer to [Microsoft 365 Management API documentation](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema).

Schema

| Field | Data type |
| --- | --- |
| lw\_id | string |
| time | timestamp |
| Id | string |
| RecordType | integer |
| CreationTime | timestamp |
| Operation | string |
| OrganizationId | string |
| UserType | integer |
| UserKey | string |
| Workload | string |
| Version | integer |
| ResultStatus | string |
| ObjectId | string |
| UserId | string |
| ClientIP | string |
| Scope | string |
| AppAccessContext | struct |
| AppAccessContext.AADSessionId | string |
| AppAccessContext.APIId | string |
| AppAccessContext.ClientAppId | string |
| AppAccessContext.ClientAppName | string |
| AppAccessContext.CorrelationId | string |
| payload | variant |

---

#### dlp\_all

Captures Data Loss Prevention (DLP) policy match events across Exchange, SharePoint, and endpoint workloads. For more information on schema, refer to [Microsoft 365 Management API docs](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema).

Schema

| Field | Data type |
| --- | --- |
| lw\_id | string |
| time | timestamp |
| Id | string |
| RecordType | integer |
| CreationTime | timestamp |
| Operation | string |
| OrganizationId | string |
| UserType | integer |
| UserKey | string |
| Workload | string |
| Version | integer |
| ResultStatus | string |
| ObjectId | string |
| UserId | string |
| ClientIP | string |
| Scope | string |
| AppAccessContext | struct |
| AppAccessContext.AADSessionId | string |
| AppAccessContext.APIId | string |
| AppAccessContext.ClientAppId | string |
| AppAccessContext.ClientAppName | string |
| AppAccessContext.CorrelationId | string |
| SharePointMetaData | struct |
| SharePointMetaData.From | string |
| SharePointMetaData.itemCreationTime | timestamp |
| SharePointMetaData.SiteCollectionGuid | string |
| SharePointMetaData.SiteCollectionUrl | string |
| SharePointMetaData.FileName | string |
| SharePointMetaData.FileOwner | string |
| SharePointMetaData.FilePathUrl | string |
| SharePointMetaData.DocumentLastModifier | string |
| SharePointMetaData.DocumentSharer | string |
| SharePointMetaData.UniqueId | string |
| SharePointMetaData.LastModifiedTime | timestamp |
| SharePointMetaData.IsViewableByExternalUsers | boolean |
| ExchangeMetaData | struct |
| ExchangeMetaData.MessageID | string |
| ExchangeMetaData.From | string |
| ExchangeMetaData.To | array<string> |
| ExchangeMetaData.CC | array<string> |
| ExchangeMetaData.BCC | array<string> |
| ExchangeMetaData.Subject | string |
| ExchangeMetaData.Sent | timestamp |
| ExchangeMetaData.RecipientCount | integer |
| EndPointMetaData | struct |
| EndPointMetaData.SensitiveInformation | array<struct> |
| EndPointMetaData.SensitiveInformation.Confidence | integer |
| EndPointMetaData.SensitiveInformation.Count | integer |
| EndPointMetaData.SensitiveInformation.Location | string |
| EndPointMetaData.SensitiveInformation.SensitiveType | string |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetections | struct |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetections.DetectedValues | array<struct> |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetections.DetectedValues.Name | string |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetections.DetectedValues.Value | string |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetections.ResultsTruncated | boolean |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes | array<struct> |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes.Confidence | integer |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes.Count | integer |
| EndPointMetaData.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes.IsMatch | boolean |
| EndPointMetaData.SensitiveInformation.SensitiveInformationTypeName | string |
| EndPointMetaData.SensitiveInformation.UniqueCount | integer |
| EndPointMetaData.EnforcementMode | string |
| EndPointMetaData.FileExtension | string |
| EndPointMetaData.FileType | string |
| EndPointMetaData.DeviceName | string |
| ExceptionInfo | string |
| PolicyDetails | array<struct> |
| PolicyDetails.PolicyId | string |
| PolicyDetails.PolicyName | string |
| PolicyDetails.Rules | array<struct> |
| PolicyDetails.Rules.RuleId | string |
| PolicyDetails.Rules.RuleName | string |
| PolicyDetails.Rules.Actions | array<string> |
| PolicyDetails.Rules.OverriddenActions | array<string> |
| PolicyDetails.Rules.Severity | string |
| PolicyDetails.Rules.RuleMode | string |
| PolicyDetails.Rules.ConditionsMatched | struct |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation | array<struct> |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.Confidence | integer |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.Count | integer |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.Location | string |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveType | string |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetections | struct |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetections.DetectedValues | array<struct> |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetections.DetectedValues.Name | string |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetections.DetectedValues.Value | string |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetections.ResultsTruncated | boolean |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes | array<struct> |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes.Confidence | integer |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes.Count | integer |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationDetailedClassificationAttributes.IsMatch | boolean |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.SensitiveInformationTypeName | string |
| PolicyDetails.Rules.ConditionsMatched.SensitiveInformation.UniqueCount | integer |
| PolicyDetails.Rules.ConditionsMatched.DocumentProperties | array<struct> |
| PolicyDetails.Rules.ConditionsMatched.DocumentProperties.Name | string |
| PolicyDetails.Rules.ConditionsMatched.DocumentProperties.Value | string |
| PolicyDetails.Rules.ConditionsMatched.OtherConditions | array<struct> |
| PolicyDetails.Rules.ConditionsMatched.OtherConditions.Name | string |
| PolicyDetails.Rules.ConditionsMatched.OtherConditions.Value | string |
| SensitiveInfoDetectionIsIncluded | boolean |

---
