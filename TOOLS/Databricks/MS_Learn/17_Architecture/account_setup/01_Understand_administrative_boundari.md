---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/01_Understand_administrative_boundari"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Understand administrative boundaries

[← overview](<_index.md>) · [Design administrative roles strategy →](<02_Design_administrative_roles_strate.md>) · section 1/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks administration is structured in four intentional layers that provide flexibility and control for securing data and enabling users. Understanding these boundaries is critical for designing an effective administration strategy.

**Administrative layers**

- **Account layer**: Centralizes tenant-wide administration and shared services (for example, identity federation, workspace management, and billing).
- **Workspace layer**: Operational boundary where teams run workloads and workspace-specific controls are applied.
- **Data governance layer**: Materialized through Unity Catalog, enables centralized governance of data and AI assets across the entire account.
- **Compute plane layer**: Describes where workloads execute and how network paths are governed.

**Layered security model**

No single layer is sufficient on its own. Administrators should avoid concentrating protections in only one boundary and consider the following instead:

- **Account-level controls** establish consistent identity and governance fundamentals (for example, metastore creation, workspace-metastore binding, identity management).
- **Workspace-level controls** shape how users operate and what execution patterns are allowed.
- **Data governance controls** provide fine-grained access control and auditing at the metastore and workspace levels.
- **Compute plane controls** determine where workloads run and which network paths the runtime can use.

This model provides administrators with the flexibility required to enable users while securing data and compute resources.
