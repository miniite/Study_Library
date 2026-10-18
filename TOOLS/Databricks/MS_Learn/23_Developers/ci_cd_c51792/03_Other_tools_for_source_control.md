---
id: "TOOLS/Databricks/MS_Learn/23_Developers/ci_cd_c51792/03_Other_tools_for_source_control"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD on Azure Databricks - Other tools for source control

[← Available tools](<02_Available_tools.md>) · [overview ↑](<_index.md>) · section 3/3 of [CI/CD on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use continuous integration and continuous delivery (CI/CD) systems with Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As an alternative to applying full CI/CD with Declarative Automation Bundles, Databricks offers options to only source-control and deploy code files and notebooks.

- [Git folder](<../ci_cd.md>): Git folders can be used to reflect the state of a remote Git repository. You can create a git folder for production to manage source-controlled source files and notebooks. Then manually pull the Git folder to the latest state, or use external CI/CD tools such as GitHub Actions to pull the Git folder on merge. Use this approach when you don't have access to external CI/CD pipelines.

  This approach works for external orchestrators such as Airflow, but note that only the code files, such as notebooks and dashboard drafts, are in source control. Configurations for jobs or pipelines that run assets in the Git folder and configurations for publishing dashboards are not in source control.
- [Git with jobs](<../../07_Data_Engineering/git/_index.md>): Git with jobs enables you to configure some job types to use a remote Git repository as the source for code files. When a job run begins, Azure Databricks takes a snapshot of the repository and runs all tasks against that version. This approach only supports limited job tasks, and only code files (notebooks and other files) are source-controlled. Job configurations such as task sequences, compute settings, and schedules are not source controlled, making this approach less suitable for multi-environment, cross-workspace deployments.
- [Git with apps](<../../19_Apps/deploy/_index.md>): Databricks Apps can deploy directly from a remote Git repository instead of uploading files to the workspace. You configure the repository on the app and deploy a branch, tag, or commit, so the running app is pinned to a specific commit. Pushes to the configured branch can [automatically redeploy](<../../19_Apps/deploy/_index.md>) the app. This works with the `databricks apps` CLI or with Declarative Automation Bundles (`git_repository` and `git_source`). For a GitHub Actions example, see [CI/CD for Databricks Apps with GitHub Actions](<../../19_Apps/cicd_github_actions/_index.md>).
