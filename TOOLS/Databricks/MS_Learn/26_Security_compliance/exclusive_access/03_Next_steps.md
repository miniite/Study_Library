---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/exclusive_access/03_Next_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model exclusive access - Next steps

[← Approach 2: Access role synced from Microsoft Entra ID](<02_Approach_2_Access_role_synced_from.md>) · [overview ↑](<_index.md>) · section 3/3 of [Model exclusive access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to model exclusive access in Databricks using role-based access control (RBAC), so users must assume a role to access sensitive data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Resource | Description |
| --- | --- |
| [Manage permissions on a group](<../../25_Administration/manage_groups/_index.md>) | Grant or revoke Assume on the access role using the UI or API. |
| [Switch roles](<../switch_roles.md>) | Use the role switcher, dedicated access mode clusters, the CLI, the API, or third-party BI tools. |
| [Workspace asset sharing controls](<../sharing_controls.md>) | Prevent users assuming the access role from sharing workspace assets the role owns. |
| [Role-based access control (RBAC) limitations](<../limitations.md>) | Understand which Azure Databricks features are not supported when assuming a role, plus other constraints such as gaps in the workspace SCIM API for group management. |
