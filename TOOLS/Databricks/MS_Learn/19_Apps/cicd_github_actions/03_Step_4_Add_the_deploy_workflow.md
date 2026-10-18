---
id: "TOOLS/Databricks/MS_Learn/19_Apps/cicd_github_actions/03_Step_4_Add_the_deploy_workflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD for Databricks Apps with GitHub Actions - Step 4. Add the deploy workflow

[← Step 3. Configure your bundle for production deployments](<02_Step_3_Configure_your_bundle_for_p.md>) · [Step 5. Wait for the app to be healthy →](<04_Step_5_Wait_for_the_app_to_be_heal.md>) · section 3/4 of [CI/CD for Databricks Apps with GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Automate Databricks Apps deployments from GitHub Actions using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add `.github/workflows/deploy.yml` to your repository:

```yaml
name: Deploy to Databricks Apps

on:
  workflow_dispatch:
  # Uncomment to deploy on every push to main once the workflow is validated.
  # push:
  #   branches: [main]

permissions:
  id-token: write # required for OIDC federation
  contents: read

jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    environment: prod
    env:
      DATABRICKS_AUTH_TYPE: github-oidc
      DATABRICKS_HOST: ${{ vars.DATABRICKS_HOST }}
      DATABRICKS_CLIENT_ID: ${{ vars.DATABRICKS_CLIENT_ID }}
    steps:
      - uses: actions/checkout@v4

      - name: Install Databricks CLI
        uses: databricks/setup-cli@main

      - name: Validate bundle
        run: databricks bundle validate --target prod

      - name: Deploy bundle
        run: databricks bundle deploy --target prod

      - name: Start or restart app
        run: databricks bundle run my_app --target prod
```

Replace `my_app` in the last step with the resource key your `databricks.yml` uses under `resources.apps`.

The runner needs the `id-token: write` permission to request an OIDC token. The `databricks/setup-cli` action reads `DATABRICKS_AUTH_TYPE=github-oidc` and handles authentication automatically.

Warning

`databricks bundle deploy` uploads source code and updates resources, but it doesn't restart the app process. If you skip the final `databricks bundle run` step, the deploy passes in CI while the app keeps serving the previous code. Always run the bundle resource after deploying.
