---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/context_based_ingress"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Context-based ingress control

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains how context-based ingress control lets you control who can reach your Databricks workspace endpoints based on identity, network source, and API scope.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Context-based ingress requires the [Premium tier](https://databricks.com/product/pricing/platform-addons).

Context-based ingress is generally available (GA), but some related features are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types):

- **Context-based ingress policies for your account**: Apply access policies to the account console, account-level Genie One, and account APIs. Enable **Context-Based Ingress: Account Policy** to get started.

- **Partner platforms as a network source**: Allowlist the IPs that third-party apps ([Power BI](https://www.microsoft.com/download/details.aspx?id=56519), [Tableau Cloud](https://help.tableau.com/current/pro/desktop/publish_tableau_online_ip_authorization.htm), and [dbt platform](https://docs.getdbt.com/docs/cloud/about-cloud/access-regions-ip-addresses)) use to connect to Azure Databricks. Azure Databricks manages and updates these IP lists automatically. Enable **Context-based ingress beta features** from the account console **Previews** page to get started.
- **Cross-workspace access**: Controls which source workspaces can reach this workspace over serverless traffic, using the same identities and allow and deny rules as other network sources.

This page provides an overview of context-based ingress control, including its core concepts, enforcement modes, auditing, and how it interacts with other network controls. To configure policies, see [Manage context-based ingress policies](#manage). For serverless egress control, see [What is serverless egress control?](<../network_policies.md>).

## Sections (read in order)

1. [Context-based ingress control overview](<01_Context_based_ingress_control_over.md>)
2. [Workspace-level vs account-level policies](<02_Workspace_level_vs_account_level_p.md>)
3. [Context-based ingress control core concepts](<03_Context_based_ingress_control_core.md>)
4. [Relationship with other controls](<04_Relationship_with_other_controls.md>)
