---
id: "TOOLS/Databricks/MS_Learn/23_Developers/flows/04_CI_CD_for_SQL_developers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD workflows on Databricks - CI/CD for SQL developers

[← CI/CD for machine learning](<03_CI_CD_for_machine_learning.md>) · [CI/CD for dashboard developers →](<05_CI_CD_for_dashboard_developers.md>) · section 4/5 of [CI/CD workflows on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about CI/CD workflows and CI/CD best practices on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL developers using Databricks SQL to manage streaming tables and materialized views can leverage Git integration and CI/CD pipelines to streamline their workflows and maintain high-quality pipelines. With the introduction of Git support for queries, SQL developers can focus on writing queries while leveraging Git to version control their `.sql` files, which enables collaboration and automation without needing deep infrastructure expertise. In addition, the SQL editor enables real-time collaboration and integrates seamlessly with Git workflows.

For SQL-centric workflows:

- Version control SQL files

  - Store .sql files in Git repositories using Databricks Git folders or external Git providers, for example, GitHub, Azure DevOps.
  - Use branches (for example, development, staging, production) to manage environment-specific changes.
- Integrate `.sql` files into CI/CD pipelines to automate deployment:

  - Validate syntax and schema changes during pull requests.
  - Deploy `.sql` files to Databricks SQL workflows or jobs.
- Parameterize for environment isolation

  - Use variables in `.sql` files to dynamically reference environment-specific resources, such as data paths or table names:

    ```sql
    CREATE OR REFRESH STREAMING TABLE ${env}_sales_ingest AS SELECT * FROM read_files('s3://${env}-sales-data')
    ```
- Schedule and monitor refreshes

  - Use SQL tasks in a Databricks Job to schedule updates to tables and materialized views (`REFRESH MATERIALIZED VIEW view_name`).
  - Monitor refresh history using system tables.

A workflow might be:

1. Develop: Write and test `.sql` scripts locally or in the Databricks SQL editor, then commit them to a Git branch.
2. Validate: During a pull request, validate syntax and schema compatibility using automated CI checks.
3. Deploy: Upon merge, deploy the .sql scripts to the target environment using CI/CD pipelines, for example, GitHub Actions or Azure Pipelines.
4. Monitor: Use Databricks dashboards and alerts to track query performance and data freshness.
