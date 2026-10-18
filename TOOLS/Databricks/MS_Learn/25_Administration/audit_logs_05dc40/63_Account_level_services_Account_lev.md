---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/63_Account_level_services_Account_lev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Account-level user and group management events

[← Account-level services - Account-level authentication events](<62_Account_level_services_Account_lev.md>) · [Account-level services - Account-level token and settings events →](<64_Account_level_services_Account_lev.md>) · section 63/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 63/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are related to account-level user and group management.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `activateUser` | A user is reactivated after being deactivated. See [Deactivate users in account](<../users/_index.md>). | - `targetUserName` - `endpoint` - `targetUserId` |
| `add` | A user is added to the Azure Databricks account. | - `targetUserName` - `endpoint` - `targetUserId` |
| `addPrincipalToGroup` | A user is added to an account-level group. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `groupMembershipType` - `targetUserName` |
| `addPrincipalsToGroup` | Users are added to an account-level group using SCIM provisioning. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `groupMembershipType` - `targetUserName` |
| `createGroup` | An account-level group is created. | - `endpoint` - `targetGroupId` - `targetGroupName` |
| `deactivateUser` | A user is deactivated. See [Deactivate users in account](<../users/_index.md>). | - `targetUserName` - `endpoint` - `targetUserId` |
| `delete` | A user is deleted from the Azure Databricks account. | - `targetUserId` - `targetUserName` - `endpoint` |
| `removeAccountAdmin` | An account admin removes account admin permissions from another user. | - `targetUserName` - `endpoint` - `targetUserId` |
| `removeGroup` | A group is removed from the account. | - `targetGroupId` - `targetGroupName` - `endpoint` |
| `removePrincipalFromGroup` | A user is removed from an account-level group. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `groupMembershipType` - `targetUserName` |
| `removePrincipalsFromGroup` | Users are removed from an account-level group using SCIM provisioning. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `targetUserName` |
| `setAccountAdmin` | An account admin assigns the account admin role to another user. | - `targetUserName` - `endpoint` - `targetUserId` |
| `updateGroup` | An account admin updates an account-level group. | - `endpoint` - `targetGroupId` - `targetGroupName` |
| `updateUser` | An account admin updates a user account. | - `targetUserName` - `endpoint` - `targetUserId` - `targetUserExternalId` |
| `usernameDomainDenied` | A user sign-up attempt is denied because the email domain is not allowed. | - `targetUserName` |
| `validateEmail` | When a user validates their email after account creation. | - `endpoint` - `targetUserName` - `targetUserId` |
