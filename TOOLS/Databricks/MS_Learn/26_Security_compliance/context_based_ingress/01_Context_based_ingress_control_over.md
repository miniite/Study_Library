---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/context_based_ingress/01_Context_based_ingress_control_over"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Context-based ingress control - Context-based ingress control overview

[← overview](<_index.md>) · [Workspace-level vs account-level policies →](<02_Workspace_level_vs_account_level_p.md>) · section 1/4 of [Context-based ingress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This article explains how context-based ingress control lets you control who can reach your Databricks workspace endpoints based on identity, network source, and API scope.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Context-based ingress control works alongside IP access lists and frontend private connectivity to enable account admins to set allow and deny rules that combine *who* is calling, *from where* they are calling, and *what* they can reach in Azure Databricks. This ensures that only trusted combinations of identity, request type, and network source can reach your workspace. Context-based ingress control is configured at the account level. A single policy can govern multiple workspaces.

Using context-based ingress, you can:

- Stop access from untrusted networks by requiring a second factor, a trusted network source, in addition to credentials.
- Allow access for SaaS clients without stable egress IPs by keying on identity instead of IP ranges.
- Limit access by allowing less trusted sources to use only certain scopes like Azure Databricks APIs or the workspace UI.
- Protect privileged automation: Constrain high-value service principals to high-trust networks only.
- Audit effectively: Capture detailed denial logs in Unity Catalog system tables to monitor blocked requests.
