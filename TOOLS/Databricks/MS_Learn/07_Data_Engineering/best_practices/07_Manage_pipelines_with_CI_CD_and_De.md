---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/07_Manage_pipelines_with_CI_CD_and_De"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Manage pipelines with CI/CD and Declarative Automation Bundles

[← Use liquid clustering for data layout](<06_Use_liquid_clustering_for_data_lay.md>) · [Streaming best practices →](<08_Streaming_best_practices.md>) · section 7/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Version-control your pipeline source code and use [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) to manage deployments across environments.

For more information, see [Create a source-controlled pipeline](<../source_controlled/_index.md>), [Convert a pipeline into a bundle project](<../convert_to_dab/_index.md>), and [Use parameters with pipelines](<../parameters/_index.md>).

### Store pipeline code in version control

Store all pipeline source files (Python and SQL) alongside your bundle configuration in a Git repository. Version-controlling the full project gives you a complete history of changes, makes collaboration easier, and lets you validate changes in a development environment before promoting them to production.

Databricks recommends [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) for managing this workflow. A bundle defines your pipeline configuration in YAML alongside your source code, and the `databricks bundle` CLI lets you validate, deploy, and run pipelines from your terminal or a CI/CD system.

### Use bundle targets for environment isolation

Bundles enable multiple *targets* (for example, `dev`, `staging`, `prod`), each with its own set of overrides for catalog names, cluster policies, notification addresses, and other settings. Combine bundle targets with pipeline parameters to inject the correct environment-specific values at deploy time, keeping your source code free of environment constants.

A typical workflow looks like this:

1. A developer works on a feature branch, deploying to a personal development pipeline in a dev catalog.
2. On merge to the main branch, a CI system runs `databricks bundle validate` and `databricks bundle deploy --target staging` to validate and deploy the pipeline to a staging environment.
3. After testing passes, the CI system deploys to production with `databricks bundle deploy --target prod`.
