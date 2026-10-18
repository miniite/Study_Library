---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/06_Review_workspace_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Review workspace settings

[← Design access control strategy](<05_Design_access_control_strategy.md>) · [Workspace compute recommendations →](<07_Workspace_compute_recommendations.md>) · section 6/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Workspace Settings Page within the Admin Console contains a large number of important settings, many of which are not covered by APIs (and thus cannot be automated). Review all these settings before a workspace is made production-ready.

Download the Security Best Practices guide from <https://www.databricks.com/trust/security-features/best-practices> and implement the suggestions accordingly.

**Critical workspace settings to review**

- **Access/Visibility Control**: Enabled by default. Controls workspace, cluster, pool, and jobs visibility.
- **Table Access Control**: Disabled by default. Consider leaving this disabled and using Unity Catalog when fine-grained table ACLs are required.
- **Enforce User Isolation**: Disabled by default. Enable to avoid using "No Isolation" clusters.
- **Container Services**: Disabled by default. Enable to allow custom Docker containers.
- **Repos Git Allow Lists**: Disabled by default. Consider enabling to limit repositories users can access.
- **Exfiltration Protections**: Consider disabling features to avoid data exfiltration:
  - Download Button for Notebook Results
  - Upload Data using UI
  - Notebook Exporting
  - Notebook Table Clipboard Feature
  - MLflow Run Artifact Download
- **Interactive Notebook Results Storage**: Enable to store results in customer account.

**Best practices for workspace settings**

- Review all workspace settings before production deployment.
- Enable features based on security and compliance requirements.
- Disable features that could enable data exfiltration for sensitive workspaces.
- Document workspace settings and rationale in your runbook.
- Use IaC (Terraform) to manage workspace settings where possible.
