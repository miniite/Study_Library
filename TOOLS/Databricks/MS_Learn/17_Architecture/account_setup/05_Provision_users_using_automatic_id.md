---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/05_Provision_users_using_automatic_id"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Provision users using automatic identity management

[← Consider cross-domain identity requirements](<04_Consider_cross_domain_identity_req.md>) · [Understand just-in-time provisioning →](<06_Understand_just_in_time_provisioni.md>) · section 5/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic identity management allows Azure Databricks to automatically sync users and groups from your identity provider without manual SCIM configuration. It replaces the previous SCIM provisioning model and eliminates configuration complexity.

Automatic identity management is enabled by default for accounts created after August 1, 2025.

**Automatic identity management capabilities**

- **Direct synchronization**: Users, service principals, groups, and nested groups synchronized directly from your identity provider.
- **Source of truth**: Your identity provider is the source of record; changes are automatically reflected in Azure Databricks.
- **Simplified configuration**: Reduces administrative overhead compared to SCIM.
- **Enhanced features**: Synchronizes nested groups and service principals from Microsoft Entra ID (not available with SCIM).

**Best practices for automatic identity management**

- Use automatic identity management as the standard method for identity synchronization (recommended for all new deployments).
- Leverage nested groups to simplify permission management.
- Use service principals for automated workloads instead of user accounts.
- Document your identity provider group structure for Azure Databricks administrators.

For detailed automatic identity management configuration, see [Automatic identity management](<../../25_Administration/automatic_identity_management/_index.md>).
