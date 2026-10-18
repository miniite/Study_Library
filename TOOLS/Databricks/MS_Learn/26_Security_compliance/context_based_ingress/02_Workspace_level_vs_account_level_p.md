---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/context_based_ingress/02_Workspace_level_vs_account_level_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Context-based ingress control - Workspace-level vs account-level policies

[← Context-based ingress control overview](<01_Context_based_ingress_control_over.md>) · [Context-based ingress control core concepts →](<03_Context_based_ingress_control_core.md>) · section 2/4 of [Context-based ingress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This article explains how context-based ingress control lets you control who can reach your Databricks workspace endpoints based on identity, network source, and API scope.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Context-based ingress control uses two kinds of policies. Workspace-level policies govern access to workspaces. Account-level policies govern access to account-level resources, such as the account console and account-level Genie One.

| Attribute | Workspace-level policy | Account-level policy |
| --- | --- | --- |
| Controls access to | Workspaces | Account-level resources (account console, account-level Genie One, account APIs) |
| Access types | Workspace UI, API, Apps runtime, Lakebase runtime | Account UI, Account API |
| Identities | All users and service principals, all users, all service principals, or selected identities | All users and service principals only |
| Network sources | Public, private, and cross-workspace | Public and private |
| Default policy | A default workspace-level policy applies to workspaces without an explicit assignment | A single fixed policy (`account-policy`), auto-attached and not detachable |
| Denial logging | Logged in `system.access.inbound_network` | Not logged (Beta) |
| Manage | [Manage workspace context-based ingress policies](<../manage_ingress_workspace/_index.md>) | [Manage account context-based ingress policies](<../manage_ingress_account.md>) |

Account-level policies are in Beta. To get started, enable **Context-Based Ingress: Account Policy**.
