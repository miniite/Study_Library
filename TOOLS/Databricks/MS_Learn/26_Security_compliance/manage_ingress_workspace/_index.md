---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_ingress_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace context-based ingress policies

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace)

<!-- explainer:start -->
> **From Microsoft Learn** - Create workspace-level context-based ingress policies and attach them to Databricks workspaces to control public, private, and cross-workspace access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows account admins how to create a workspace-level network policy, configure its ingress rules for public, private, and cross-workspace access, and attach it to workspaces.

For an overview of context-based ingress control, including enforcement modes, auditing, how ingress interacts with other network controls, and the API and Terraform options, see [Context-based ingress control](<../context_based_ingress/_index.md>). For serverless egress control, see [What is serverless egress control?](<../network_policies.md>).

To manage the account-level policy, see [Manage account context-based ingress policies](<../manage_ingress_account.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Check denial logs](<02_Check_denial_logs.md>)
