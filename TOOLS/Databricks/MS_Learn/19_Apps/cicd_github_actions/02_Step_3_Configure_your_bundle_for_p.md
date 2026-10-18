---
id: "TOOLS/Databricks/MS_Learn/19_Apps/cicd_github_actions/02_Step_3_Configure_your_bundle_for_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD for Databricks Apps with GitHub Actions - Step 3. Configure your bundle for production deployments

[← Requirements](<01_Requirements.md>) · [Step 4. Add the deploy workflow →](<03_Step_4_Add_the_deploy_workflow.md>) · section 2/4 of [CI/CD for Databricks Apps with GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Automate Databricks Apps deployments from GitHub Actions using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In `databricks.yml`, declare an explicit workspace `host` and `root_path` on your `prod` target. This ensures the bundle deploys to the same location on every run. Production-mode validation requires both fields unless `run_as` is set to a service principal. See [Declarative Automation Bundles deployment modes](<../../23_Developers/deployment_modes.md>).

### Git source

Use `git_source` so that deployments pull code directly from your Git repository instead of uploading files to the workspace. This avoids the extra `sync` step and keeps the deployed code in sync with your repository.

```yaml
targets:
  prod:
    mode: production
    workspace:
      host: https://my-workspace.cloud.databricks.com
      root_path: /Workspace/Users/<service-principal-or-owner>/.bundle/${bundle.name}/${bundle.target}
    resources:
      apps:
        my_app:
          name: my-app
          git_repository:
            url: https://github.com/org/repo
          git_source:
            branch: main
            source_code_path: apps/my-app
```

Replace `<service-principal-or-owner>` with the workspace user that owns the bundle artifacts, typically the service principal application ID. Replace the `git_repository` URL with your GitHub repository URL. If your app code is at the repository root, omit `source_code_path`. See [app](<../../23_Developers/resources/_index.md>).

For private repositories, configure a Git credential on the app's service principal before deploying. See the CLI instructions in [Deploy from a Git repository](<../deploy/_index.md>).

### Workspace source

Use `source_code_path` to upload app files from your local repository to the workspace during deployment.

```yaml
targets:
  prod:
    mode: production
    workspace:
      host: https://my-workspace.cloud.databricks.com
      root_path: /Workspace/Users/<service-principal-or-owner>/.bundle/${bundle.name}/${bundle.target}
    resources:
      apps:
        my_app:
          name: my-app
          source_code_path: ./app
```

Replace `<service-principal-or-owner>` with the workspace user that owns the bundle artifacts, typically the service principal application ID. Replace `./app` with the path to your app's source code relative to `databricks.yml`. See [app](<../../23_Developers/resources/_index.md>).
