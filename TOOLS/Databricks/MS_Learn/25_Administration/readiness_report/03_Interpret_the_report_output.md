---
id: "TOOLS/Databricks/MS_Learn/25_Administration/readiness_report/03_Interpret_the_report_output"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management readiness report - Interpret the report output

[← Run the readiness report](<02_Run_the_readiness_report.md>) · [Error categories and remediation →](<04_Error_categories_and_remediation.md>) · section 3/4 of [Automatic identity management readiness report](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Find external ID and group membership divergences between Azure Databricks and your identity provider with the automatic identity management readiness report.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The CSV export contains the following columns:

- `principalId`: The Azure Databricks internal ID.
- `principalType`: The type of principal for the principal ID. This can be a user, group, or service principal.
- `category`: The error category for the principal ID. See [Error categories and remediation](#error-categories) for more information.
- `localPrincipalExternalId`: The external ID stored in Azure Databricks for the provisioned Azure Databricks principal.
- `localPrincipalName`: The username, application ID, or group name stored in Azure Databricks for the provisioned Azure Databricks principal.
- `idpPrincipalExternalId`: The external ID stored in the identity provider for a given principal.
- `idpPrincipalName`: The username, application ID, or group name stored in the identity provider for a given principal.
- `localPrincipalDisplayName`: The display name stored in Azure Databricks for the provisioned Azure Databricks principal.
- `idpPrincipalDisplayName`: The display name stored in the identity provider for a given principal.
- `localMembersWithExternalId`: Semicolon-separated internal IDs of group members that have an external ID but are not members in the identity provider group.
- `localMembersWithoutExternalId`: Semicolon-separated internal IDs of group members that exist only in Azure Databricks and have no external ID.
- `hasMoreLocalMembersWithExternalId`: Whether there are more `localMembersWithExternalId` members than are provided in the CSV.
- `hasMoreLocalMembersWithoutExternalId`: Whether there are more `localMembersWithoutExternalId` members than are provided in the CSV.
- `failureReason`: The reason the principal's scan failed.
