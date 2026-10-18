---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab/07_Set_up_CI_CD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project - Set up CI/CD

[← Promote across environments with targets](<06_Promote_across_environments_with_t.md>) · [overview ↑](<_index.md>) · section 7/7 of [Convert a pipeline into a bundle project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because a converted pipeline is defined entirely as a bundle (YAML plus source files in Git), setting up continuous integration and continuous delivery (CI/CD) for it means running the bundle commands from a CI system such as GitHub Actions or Azure DevOps. On each pull request, a good baseline runs:

1. `pytest` against your unit-testable transformation functions. See [Unit testing for pipelines](<../unit_testing/_index.md>).
2. `databricks bundle validate --target <env>` to catch configuration errors.
3. Optionally, a `databricks bundle run` in a scratch target to exercise expectations against sample data.

The following GitHub Actions workflow deploys to staging on merge to `main`, using OpenID Connect (OIDC) federation instead of a stored token:

```yaml
# .github/workflows/deploy.yml
name: Deploy pipeline bundle

on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging
    env:
      DATABRICKS_AUTH_TYPE: github-oidc
      DATABRICKS_HOST: ${{ vars.DATABRICKS_HOST }}
      DATABRICKS_CLIENT_ID: ${{ vars.DATABRICKS_CLIENT_ID }} # Service principal application ID
    steps:
      - uses: actions/checkout@v4

      - name: Install Databricks CLI
        uses: databricks/setup-cli@main

      - name: Validate bundle
        run: databricks bundle validate --target staging

      - name: Deploy bundle
        run: databricks bundle deploy --target staging
```

Gate the production deploy behind a manual approval (for example, a second job that requires a GitHub Environment approval, or a separate stage in Azure DevOps) so a person explicitly approves each promotion. The production job runs `databricks bundle deploy --target prod` using a service principal scoped to the production workspace. For more, see [CI/CD on Azure Databricks](<../../23_Developers/ci_cd_c51792/_index.md>).

## Troubleshooting

| Issue | Solution |
| --- | --- |
| “`databricks.yml` not found” error when running `bundle generate` | Currently, the `bundle generate` command doesn't create the bundle configuration file (`databricks.yml`) automatically. You must create the file using `databricks bundle init` or manually. |
| Existing pipeline settings don't match the values in the generated pipeline YAML configuration | The pipeline ID does not appear in the bundle configuration YML file. If you notice any other missing settings, you can manually apply them. |

## Tips for success

- Always use version control. If you aren't using Databricks Git folders, store your project subdirectories and files in a Git or other version-controlled repository or file system.
- Test your pipeline in a non-production environment (such as a “development” or “test” environment) before deploying it to a production environment. It's easy to introduce a misconfiguration by accident.

## Additional resources

For more information about using bundles to define and manage data processing, see:

- [What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>)
- [Develop pipelines with Declarative Automation Bundles](<../../23_Developers/pipelines_tutorial/_index.md>). This topic covers creating a bundle for a new pipeline rather than an existing one, with version-controlled source files for processing that you provide.
