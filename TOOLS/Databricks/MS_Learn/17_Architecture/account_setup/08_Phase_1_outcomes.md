---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/08_Phase_1_outcomes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Phase 1 outcomes

[← Account and identity recommendations](<07_Account_and_identity_recommendatio.md>) · [overview ↑](<_index.md>) · section 8/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After completing Phase 1, you should have the following:

- Administrative role strategy designed (for example, account admin, workspace admin, metastore admin).
- Identity federation strategy defined (account-first provisioning with automatic identity management).
- SSO strategy designed with Microsoft Entra ID integration and MFA requirements.
- User provisioning strategy defined (automatic identity management + JIT provisioning).
- Cross-domain identity requirements identified (if applicable).
- Administrative responsibilities and escalation procedures documented.
- Service principal strategy designed for automated workloads.

**Next phase**: [Phase 2: Design workspace strategy](<../workspace_strategy/_index.md>)

**Implementation guidance**: For step-by-step instructions to implement your account and identity strategy, see [Manage users, service principals, and groups](<../../25_Administration/users_groups/_index.md>).
