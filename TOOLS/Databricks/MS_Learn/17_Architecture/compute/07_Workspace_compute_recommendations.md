---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/07_Workspace_compute_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Workspace compute recommendations

[← Review workspace settings](<06_Review_workspace_settings.md>) · [Phase 8 outcomes →](<08_Phase_8_outcomes.md>) · section 7/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Use serverless compute as the primary option for SQL, notebooks, jobs, and Lakeflow pipelines.
- Create initial configuration for clusters and SQL warehouses, then refine based on realistic loads.
- Keep cost/performance tradeoff in mind when designing for capacity.
- Use cluster policies to restrict permissions and enforce reasonable cluster sizes.
- Use usage policies to attribute serverless costs to departments or projects.
- Monitor usage through system tables and pre-built dashboards.
- Enable workspace access control for production environments.
- Carefully review workspace settings before production deployment.

**Avoid these patterns**

- Do not manually create clusters without cluster policies in production.
- Do not allow unlimited cluster sizes or instance types without controls.
- Do not skip testing with realistic workloads before finalizing cluster sizes.
- Avoid enabling features that could enable data exfiltration without security review.
- Do not deploy to production without reviewing all workspace settings.
