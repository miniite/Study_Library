---
id: "TOOLS/Databricks/MS_Learn/23_Developers/best_practices/06_Testing_and_observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Developer best practices on Databricks - Testing and observability

[← General development](<05_General_development.md>) · [overview ↑](<_index.md>) · section 6/6 of [Developer best practices on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about development and CI/CD best practices and workflows recommended by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices](https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Implement testing layers

Use three layers of testing that match how your bundles move toward production:

1. **Unit tests**: Keep business logic in importable `src/` modules and cover it with `pytest` or an equivalent framework. Run these on every pull request so failures block merges.
2. **Bundle validation**: Run `bundle validate` locally. In CI, prefer `bundle deploy` to a non-production workspace to catch YAML and resource-mapping issues before production deploys.
3. **Integration tests in staging**: After deploying to staging, run end-to-end jobs with completion checks and critical data-quality assertions such as row-count or schema expectations.

Treat "all tests pass on the main branch and in staging" as the gate for promoting artifacts to production.

For Lakeflow pipelines, use the built-in development and validation features rather than ad-hoc notebook runs. Test pipeline logic against small, representative datasets that include records with errors, and use development mode to validate changes before updating production tables.

### Treat logging as part of deployment

For Declarative Automation Bundles-deployed workloads, treat metrics and logging as part of the deployment contract rather than something each project defines independently.

- Emit structured logs consistently across jobs, pipelines, and tasks. Include the bundle name, target environment, workload name, run identifier, and any business identifier needed to trace failures.
- Track a standard set of operational metrics for every production workload: run status, duration, retry count, and throughput or freshness indicators where relevant.
- Encode these conventions in shared libraries, reusable workload definitions, or bundle templates so teams do not have to recreate observability patterns for each project.
