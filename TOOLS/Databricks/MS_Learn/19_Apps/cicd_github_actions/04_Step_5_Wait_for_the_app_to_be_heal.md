---
id: "TOOLS/Databricks/MS_Learn/19_Apps/cicd_github_actions/04_Step_5_Wait_for_the_app_to_be_heal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD for Databricks Apps with GitHub Actions - Step 5. Wait for the app to be healthy

[← Step 4. Add the deploy workflow](<03_Step_4_Add_the_deploy_workflow.md>) · [overview ↑](<_index.md>) · section 4/4 of [CI/CD for Databricks Apps with GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Automate Databricks Apps deployments from GitHub Actions using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends adding a status-polling step after deployment. `databricks bundle run` exits as soon as it signals the app to start, but the app might not be running yet. It can still fail during startup due to issues like missing dependencies, a missing environment variable, or a port conflict. Adding a polling step ensures that a failed startup also fails the workflow:

```yaml
- name: Wait for app to be running
  env:
    APP_NAME: my-app
  run: |
    for i in $(seq 1 20); do
      STATE=$(databricks apps get "$APP_NAME" --output json | jq -r '.app_status.state')
      echo "Attempt $i/20: state=$STATE"
      if [ "$STATE" = "RUNNING" ]; then
        exit 0
      fi
      sleep 15
    done
    echo "App did not reach RUNNING state within 5 minutes" >&2
    exit 1
```

Set `APP_NAME` to the value your `databricks.yml` declares under `resources.apps.<key>.name`, not the bundle resource key.

## Handling an existing app

App names are unique across the workspace. The `bundle deploy` step fails with `An app with the same name already exists` when another bundle (or a manually-created app) already owns an app of that name. Bind your bundle to the existing app instead of recreating it.

Run this once locally to attach the bundle to the existing app:

```bash
databricks bundle deployment bind my_app <existing-app-name> --target prod --auto-approve
```

Then re-run the workflow. Subsequent deployments reuse the binding.

If the existing app has server-side configuration (such as `budget_policy_id`) that is not in your `databricks.yml`, copy it into the bundle file before re-deploying. Mismatches appear as a Terraform "inconsistent result" error during the bundle deploy step.

## Choosing a trigger

Start with `workflow_dispatch` so the first deployment is manual. Once a few runs succeed, add `push: branches: [main]` to deploy on every merge.

For an additional safety gate, configure the `prod` environment with required reviewers in **Settings** > **Environments** > **prod** > **Deployment protection rules**. Each workflow run waits for an approver before the deploy job starts.

## Additional resources

- [Set up workload identity federation](<../../23_Developers/provider_github.md>) to configure the GitHub Actions federation policy on your service principal.
- [Declare an app as a bundle resource](<../../23_Developers/resources/_index.md>) to add your app to `databricks.yml`.
- [Configure app permissions](<../permissions.md>) to control who can manage or use the deployed app.
- [Learn about Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) for more on the bundle lifecycle and deployment modes.
- [Use GitHub Actions with Azure Databricks](<../../23_Developers/github/_index.md>) for guidance on jobs and pipelines beyond apps.
