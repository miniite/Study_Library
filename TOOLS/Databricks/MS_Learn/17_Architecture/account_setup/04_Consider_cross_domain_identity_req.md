---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/04_Consider_cross_domain_identity_req"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Consider cross-domain identity requirements

[← Design identity strategy](<03_Design_identity_strategy.md>) · [Provision users using automatic identity management →](<05_Provision_users_using_automatic_id.md>) · section 4/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some enterprises have multiple email domains, such as one used exclusively for emails and another for user access. This setup is supported in Azure Databricks by providing appropriate mapping in SCIM provisioning or identity provider configuration.

**Cross-domain identity scenarios**

- Email domain versus access domain: Users have different email addresses for communication rather than authentication.
- Merged organizations: Multiple organizations with different email domains consolidated into single Azure Databricks account.
- Multi-brand enterprises: Different business units using separate email domains but shared Azure Databricks platform.

**Best practices for cross-domain identity:**

- Map email addresses correctly in SCIM attribute mappings.
- Test authentication flows for users from all domains before production rollout.
- Document domain mapping configurations for operational teams.
- Ensure identity provider supports multi-domain scenarios.
