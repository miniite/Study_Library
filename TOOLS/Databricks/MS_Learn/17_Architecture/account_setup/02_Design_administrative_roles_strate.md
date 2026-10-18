---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/02_Design_administrative_roles_strate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Design administrative roles strategy

[← Understand administrative boundaries](<01_Understand_administrative_boundari.md>) · [Design identity strategy →](<03_Design_identity_strategy.md>) · section 2/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides five admin roles with different scopes of control. Design your administrative role strategy based on organizational structure, governance model, and separation of duties requirements.

**Global admin roles**

| Admin Type | Scope | Key Responsibilities |
| --- | --- | --- |
| Account admin | Account-wide | Manage account settings, billing, identity configuration, workspace creation, Unity Catalog metastores, cloud resource allocation |
| Workspace admin | Single workspace | Manage workspace identities, access control, settings, features, compute policies |

**Feature-specific admin roles**

| Admin Type | Scope | Key Responsibilities |
| --- | --- | --- |
| Metastore admin | Unity Catalog metastore | Optional role for managing storage of Unity Catalog objects at metastore level, managing data centrally across workspaces |
| Marketplace admin | Account-wide | Manage Marketplace provider profile, create and manage Marketplace listings |
| Billing admin | Account-wide | View budgets and manage serverless usage policies across the account |

**Administrative role design patterns**

- **Centralized administration**: Small team of account admins manages all workspaces and metastores (suitable for small organizations)
- **Federated administration**: Account admins handle account-level services, workspace admins manage their workspaces, metastore admins manage data governance (suitable for large organizations)
- **Segregated duties**: Separate individuals for account admin, billing admin, and metastore admin roles to enforce compliance (suitable for regulated industries)

**Best practices for administrative roles**

- Limit account admin privileges to two or three trusted individuals.
- Use workspace admins for day-to-day workspace management.
- Assign metastore admin role based on governance model (centralized versus decentralized).
- Enable audit logging to track admin activities across all layers.
- Document administrative responsibilities and escalation procedures.
- Use groups for admin roles rather than individual users where possible.
- Enforce segregation of duties between administrative accounts.

Note

If no users in your Microsoft Entra ID tenant have yet logged in to the account console, you or another user in your tenant must log in as the first account admin. To do this, you must be a Microsoft Entra ID Global Administrator, but only when you first log in to the Azure Databricks Account Console. Upon first login, you become an Azure Databricks account admin and no longer need the Microsoft Entra ID Global Administrator role to access the Azure Databricks account. As the first account admin, you can assign users in the Microsoft Entra ID tenant as additional account admins (who can assign more account admins). Additional account admins do not require specific roles in Microsoft Entra ID. See [Manage users, service principals, and groups](<../../25_Administration/users_groups/_index.md>).
