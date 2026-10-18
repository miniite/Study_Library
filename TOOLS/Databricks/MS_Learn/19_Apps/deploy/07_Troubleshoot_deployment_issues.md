---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy/07_Troubleshoot_deployment_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app - Troubleshoot deployment issues

[← Roll back to a previous version](<06_Roll_back_to_a_previous_version.md>) · [overview ↑](<_index.md>) · section 7/7 of [Deploy a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your app fails to deploy or doesn't run as expected, try the following troubleshooting steps:

- Check logs for error messages or runtime output.
- Validate `app.yaml` syntax and settings.
- Verify that secrets and environment variables in the `env` section resolve properly.
- Confirm that all required dependencies are included or installed.
- If your workspace uses Private Link or restricted egress network policies, verify that the required domains are allowlisted. Missing egress allowlist entries are a common cause of deployment failures in Private Link environments. See [Deploy apps in Private Link environments](<../networking/_index.md>).

For Git repository deployments:

- For private repositories, verify that the app's service principal has a Git credential configured.
- Verify that the Git repository URL is correct and that the Git reference (branch, tag, or commit) exists in the repository.
- If a workspace admin enforces Git-only deployments, you can't deploy or start an app unless it has a Git repository configured.
- If you deploy from the CLI, API, or Declarative Automation Bundles, create the app first, then add the Git credential to the app's service principal.

## Additional resources

- [Logging and Monitoring for Databricks Apps](<../monitor/_index.md>)
- [Configure permissions for a Databricks app](<../permissions.md>)
- [Configure Databricks app execution with `app.yaml`](<../app_runtime.md>)
