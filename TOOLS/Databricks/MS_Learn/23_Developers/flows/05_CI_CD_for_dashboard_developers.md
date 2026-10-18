---
id: "TOOLS/Databricks/MS_Learn/23_Developers/flows/05_CI_CD_for_dashboard_developers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD workflows on Databricks - CI/CD for dashboard developers

[← CI/CD for SQL developers](<04_CI_CD_for_SQL_developers.md>) · [overview ↑](<_index.md>) · section 5/5 of [CI/CD workflows on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about CI/CD workflows and CI/CD best practices on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/flows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks supports integrating dashboards into CI/CD workflows using [Declarative Automation Bundles](<../bundles_ac2b9f.md>). This capability enables dashboard developers to:

- Version-control dashboards, which ensures auditability and simplifies collaboration between teams.
- Automate deployments of dashboards alongside jobs and pipelines across environments, for end-to-end alignment.
- Reduce manual errors and ensure that updates are applied consistently across environments.
- Maintain high-quality analytics workflows while adhering to CI/CD best practices.

For dashboards in CI/CD:

- Use the `databricks bundle generate` command to export existing dashboards as JSON files and generate the YAML configuration that includes it in the bundle:

  ```yaml
  resources:
    dashboards:
      sales_dashboard:
        display_name: 'Sales Dashboard'
        file_path: ./dashboards/sales_dashboard.lvdash.json
        warehouse_id: ${var.warehouse_id}
  ```
- Store these `.lvdash.json` files in Git repositories to track changes and collaborate effectively.
- Automatically deploy dashboards in CI/CD pipelines with `databricks bundle deploy`. For example, the GitHub Actions step for deployment:

  ```yaml
  name: Deploy Dashboard
    run: databricks bundle deploy --target=prod
  env:
    DATABRICKS_TOKEN: ${{ secrets.DATABRICKS_TOKEN }}
  ```
- Use variables, for example `${var.warehouse_id}`, to parameterize configurations like SQL warehouses or data sources, ensuring seamless deployment across dev, staging, and production environments.
- Use the `bundle generate --watch` option to continuously sync local dashboard JSON files with changes made in the Databricks UI. If discrepancies occur, use the `--force` flag during deployment to overwrite remote dashboards with local versions.

For information about dashboards in bundles, see [dashboard resource](<../resources/_index.md>). For details about bundle commands, see [`bundle` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands).
