---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/workspace_strategy/06_Workspace_strategy_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 2: Design workspace strategy - Workspace strategy recommendations

[← Example workspace deployments](<05_Example_workspace_deployments.md>) · [overview ↑](<_index.md>) · section 6/6 of [Phase 2: Design workspace strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Design your Azure Databricks workspace architecture aligned with organizational structure, security requirements, and operational needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Split SDLC environments into separate workspaces (at least Dev and Prod, but possibly more depending on requirements).
- Use automation tools such as Terraform whenever possible to minimize human error and establish repeatable deployment patterns.
- Start with serverless workspaces and switch to classic workspaces only when you have specific network or compliance requirements.
- Document workspace split strategy and naming conventions.
- Create an administrative workspace per region for managing Unity Catalog resources.

**Avoid these patterns**

- Do not create separate workspaces for individual teams or small projects (use Unity Catalog catalogs and schemas for isolation instead).
- Do not deploy more than 50-100 workspaces without strong justification and robust automation.
- Do not split workspaces unnecessarily (balance isolation needs with operational complexity).
- Avoid ad-hoc workspace creation without following naming conventions.

## Phase 2 outcomes

After completing Phase 2, you should have:

- Workspace deployment model selected (serverless vs classic workspaces).
- Workspace split strategy designed based on organizational needs (for example, environment, business unit, region, compliance).
- Understanding of resource limits and mitigation strategies.
- Workspace naming convention defined.
- Security modes understood (standard vs dedicated).
- Example deployment architecture documented.
- Automation strategy planned for workspace provisioning.

**Next phase**: [Phase 3: Design Unity Catalog architecture](<../unity_catalog/_index.md>)
