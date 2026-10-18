---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/05_How_group_membership_sync_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - How group membership sync works

[← How automatic identity management matches identities](<04_How_automatic_identity_management.md>) · [Nested groups and service principals →](<06_Nested_groups_and_service_principa.md>) · section 5/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management is enabled, Azure Databricks refreshes user group memberships from your identity provider during activities that trigger authentication and authorization checks, for example, browser logins, token authentication, or job runs. This ensures that group-based permissions in Azure Databricks stay synced with changes made in your identity provider.

When Azure Databricks refreshes group memberships, it fetches transitive (nested) group memberships from your identity provider. This means that if a user is a member of Group A, and Group A is a member of Group B, Azure Databricks recognizes the user as having membership in both groups. Azure Databricks only fetches memberships for groups that have been added to Azure Databricks. It does not sync or reconstruct the full parent group hierarchy from your identity provider.

Azure Databricks refreshes group memberships on different schedules depending on the activity:

- **Browser logins**: Group memberships sync if more than 5 minutes have passed since the last sync.
- **Other activities** (for example, token authentication or running jobs): Azure Databricks refreshes group memberships based on how long ago the last sync occurred:
  - **Less than 10 minutes**: No refresh occurs.
  - **10 to 40 minutes**: Azure Databricks triggers an asynchronous refresh in the background. The request that triggers the refresh might still use the previous group memberships. The refreshed memberships apply to subsequent requests.
  - **More than 40 minutes**: Azure Databricks refreshes group memberships before completing the request.
