---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/07_Account_and_identity_recommendatio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Account and identity recommendations

[← Understand just-in-time provisioning](<06_Understand_just_in_time_provisioni.md>) · [Phase 1 outcomes →](<08_Phase_1_outcomes.md>) · section 7/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Authenticate via single sign-on (SSO) at the account level with your identity provider.
- Leverage multi-factor authentication (MFA) in your identity provider for enhanced security.
- Use SCIM or automatic identity management to synchronize users and groups to the account console.
- Enable just-in-time (JIT) provisioning for automated user onboarding.
- Limit the number of account admin users (2-3 trusted individuals).
- Enforce segregation of duties between administrative accounts.
- Restrict workspace admins based on organizational structure and governance requirements.
- Use OAuth authentication for service principals.
- Use service principals to run administrative tasks and production workloads.
- Automate all administrative operations using Terraform or similar tools.
- Document administrative roles, responsibilities, and escalation procedures.
- Use groups for admin roles rather than individual users where possible.

**Evaluate based on requirements**

- Consider cross-domain identity requirements if your organization uses multiple email domains.
- Balance administrative role granularity with operational complexity.
- Consider emergency access procedures for identity provider outages.
- Plan for identity provider maintenance windows and SSO failover scenarios.
