---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/03_Design_identity_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Design identity strategy

[← Design administrative roles strategy](<02_Design_administrative_roles_strate.md>) · [Consider cross-domain identity requirements →](<04_Consider_cross_domain_identity_req.md>) · section 3/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Identity federation enables centralized management of users, service principals, and groups at the account level, and then assigns those identities access to specific workspaces. Design your identity strategy to balance centralized control with operational flexibility.

**Identity types in Azure Databricks:**

- Users: User identities recognized by Azure Databricks and represented by email addresses.
- Service principals: Identities for use with jobs, automated tools, and systems such as scripts, apps, and CI/CD platforms.
- Groups: Collections of identities for managing group access to workspaces, data, and other securable objects.

**Identity federation benefits:**

- Centralized management: Configure users, groups, and service principals at the account level.
- Simplified administration: Assign account-level identities to multiple workspaces without recreating them.
- Unified governance: Single source of truth for identity management across all workspaces.

- Automated provisioning: Use automatic identity management to synchronize identities from Microsoft Entra ID.

![Account-level identity diagram](<../../_media/account_level_identity_diagram_35602a_1d4bfe.png>)

Azure Databricks enables identity federation by default for all new workspaces, and you cannot disable it.

For comprehensive identity management documentation, see [Manage users, service principals, and groups](<../../25_Administration/users_groups/_index.md>).
