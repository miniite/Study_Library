---
id: "TOOLS/Databricks/MS_Learn/23_Developers/best_practices/05_General_development"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Developer best practices on Databricks - General development

[← Bundle management](<04_Bundle_management.md>) · [Testing and observability →](<06_Testing_and_observability.md>) · section 5/6 of [Developer best practices on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about development and CI/CD best practices and workflows recommended by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices](https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use service principals or OIDC

Use service principals for all non-development automation to decouple automated workflows from individual user accounts and ensure jobs continue running when internal users leave. See [Service principals](<../../25_Administration/service_principals.md>).

- **Use separate service principals for deployment and runtime.** A dedicated deployment service principal for bundle deployments should have minimal data access. Each production job or pipeline should have its own run-as service principal scoped only to the data and resources that workload requires. This separation ensures deployments remain safe when you rotate or tighten data-access permissions, and avoids coupling infrastructure changes to production data access.
- **Regulated industries**: Use Workload Identity Federation (OIDC) for CI/CD. This eliminates long-lived secrets in GitHub Actions or Azure DevOps. See [Enable workload identity federation in CI/CD](<../oauth_federation_provider.md>).

### Use Databricks developer tools

Develop in the Databricks workspace UI using Git Folders, or in a local IDE. If you use Visual Studio Code or a compatible fork, install the official Databricks extension for:

- Databricks-specific agent skills
- Unity Catalog and file system access
- Remote development capabilities to run workloads on Databricks compute

For more information, see [Databricks IDE extension](<../vscode_ext.md>).

### Minimize business logic in notebooks

Do not treat notebooks as the primary container for business logic. Use them only for exploration and visualization.

- **Python**: Put core logic into importable `.py` modules in `src/` or `src/py/`, and call those functions from notebooks.
- **SQL**: Keep queries in `.sql` files in `src/` or `src/sql/`, and reference those files from jobs and pipelines rather than inlining SQL in notebooks.

Use notebooks only as thin orchestration and visualization layers that call the underlying code. This approach makes testing and reuse easier.

When migrating a notebook-heavy project, do it incrementally. Extract one reusable module or SQL file at a time, and use Declarative Automation Bundles to bring migrated assets under the same deployment and testing workflow as the rest of the project.

### Pass context dynamically

Avoid static variables for task dependencies. Use dynamic value references like `{{tasks.<task_key>.values.<value_key>}}` to pass runtime context between tasks in a multi-stage job.
