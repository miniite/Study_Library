---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/context_based_ingress/04_Relationship_with_other_controls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Context-based ingress control - Relationship with other controls

[← Context-based ingress control core concepts](<03_Context_based_ingress_control_core.md>) · [overview ↑](<_index.md>) · section 4/4 of [Context-based ingress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This article explains how context-based ingress control lets you control who can reach your Databricks workspace endpoints based on identity, network source, and API scope.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Workspace IP access lists**: Evaluated together with the context-based ingress policy using a logical AND, with no strict sequence between the two. A request is allowed only if both the IP access list and the ingress policy permit it. Workspace IP access lists can further narrow access but cannot widen it.
- **Serverless egress control**: Complements ingress policies by controlling outbound network traffic from serverless compute. See [Manage network policies](<../network_policies.md>).
- **Cross-workspace access**: Controls which source workspaces can reach a workspace over serverless traffic, in addition to the network-source and identity controls on this page. See [Cross-workspace access](<../cross_workspace_access.md>).
- **OpenSharing recipient IP access lists**: Context-based ingress does not apply to OpenSharing recipient IP access lists. These are a separate control for open recipients that providers configure per recipient. See [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../../10_Data_sharing/access_list.md>).

Tip

To reduce complexity, Databricks recommends using the context-based ingress policy as your only policy engine rather than also maintaining IP access lists. If your workspaces already have IP access lists, see [Migrate workspace IP access lists to context-based ingress](<../migrate_to_context_based_ingress/_index.md>).

- **Front-end private connectivity**: For workspace policies and a given registered endpoint, endpoints allowed in either context-based ingress or the `databricks_ui_api` private endpoint are allowed. However, if the workspace's context-based ingress policy has a deny rule that denies all `databricks_ui_api` endpoints, then no `databricks_ui_api` endpoint can access Azure Databricks. See [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).
- **Allow Public Network Access toggle**: When **Allow Public Network Access** is **Enabled**, workspace IP access lists are evaluated. Otherwise, all public ingress is blocked and workspace public ingress policies are not evaluated.

## Manage context-based ingress policies

Configure and attach policies at the level that matches the resource you want to protect:

| Task | Description |
| --- | --- |
| [Manage workspace context-based ingress policies](<../manage_ingress_workspace/_index.md>) | Create a workspace-level policy, configure public, private, and cross-workspace rules, and attach it to workspaces. |
| [Cross-workspace access](<../cross_workspace_access.md>) | Control serverless network traffic between workspaces with cross-workspace ingress and egress rules. |

To configure public and private rules on the account-level policy that protects account-level resources, see [Manage account context-based ingress policies](<../manage_ingress_account.md>).

## API and Terraform

In addition to the account console, you can manage context-based ingress policies programmatically:

- **REST API**: Use the Azure Databricks REST API to manage network policies.
- **Terraform**: Use the Azure Databricks Terraform provider to manage ingress policies as infrastructure as code.

## Best practices

- Begin with dry run mode to observe impacts without breaking access.
- Use identity-based rules where possible for SaaS clients that rotate IPs.
- Apply deny rules to privileged service principals first to limit affected area.
- Keep policy names clear and consistent.

## Availability

Note

Context-based ingress control is not available in the Azure West India region, Azure Government, or Azure China regions. Use [IP access lists](<../ip_access_list.md>) instead.
