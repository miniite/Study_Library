---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_rollback_deployments/04_Roll_back_a_deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover from a bad Flex Consumption plan app deployment - Roll back a deployment

[← Prepare your deployment to manage app settings](<03_Prepare_your_deployment_to_manage.md>) · [Validate before merging →](<05_Validate_before_merging.md>) · section 4/5 of [Recover from a bad Flex Consumption plan app deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to recover from a bad deployment to an app running in the Flex Consumption plan by rolling back or rolling forward through your deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rolling back means re-running a previous successful run. A re-run checks out the **original commit SHA** that triggered that run (not the current branch HEAD), so it rebuilds and deploys the code and settings file from that point in time. You don't need new commits.

To roll back a deployment by re-running a previous successful run:

**GitHub Actions**

1. Go to the **Actions** tab in your GitHub repository.
1. Find the last **successful** workflow run before the bad deployment.
1. Select **Re-run all jobs**.
1. The workflow checks out that run's commit, rebuilds, deploys the code, and syncs the app settings from that commit's `app-settings.json`.

**Azure Pipelines**

1. Go to **Pipelines** in your Azure DevOps project.
1. Find the last **successful** pipeline run.
1. Select **Rerun**.
1. The pipeline rebuilds from that run's source commit and deploys the code and settings.

---

### What re-running rebuilds

The re-run rebuilds the code from the old commit. It doesn't reuse the original binary artifact. This behavior means:

- With pinned dependency lock files (`package-lock.json`, `requirements.txt`, and so on), the output is functionally identical.
- Build time is the same as a normal deployment. It's not instant.
- External dependencies fetched at build time (NuGet, npm, pip) must still be available.

### Roll back considerations

- Pin your dependency lock files (`package-lock.json`, `requirements.txt`, or locked `.csproj` versions) in source control. Pinned lock files ensure that re-running a deployment produces a functionally identical build regardless of when the re-run happens.

- Re-running uses the workflow or pipeline YAML from the original commit. However, secrets and pipeline variables resolve to their current values at the time that they are re-run. When you rotate your secrets between the original run and a re-run, the new secret value is used.

- A re-run restores your deployed app to a known-good state, but it doesn't change your Git history. Your branch HEAD still points to the broken commit.

- What re-running doesn't restore: 

    - Azure resource configuration managed outside your deployment, including hosting plans, networking, and identity assignments.
    - Data or schema changes in downstream services, such as databases, message queues, and storage.
    - Key Vault secret values. Only Key Vault references are maintained in source control. Rotating secrets is a Key Vault operation.

- Test your rollback process regularly. Don't wait for a production incident to discover it's broken.

### Fix the branch after a rollback

Because the next push-triggered run redeploys the broken commit, other developers pulling the branch still see the broken code. You must fix this situation with one of these actions:

- Create a hotfix commit that addresses the issue, which is essentially a roll forward operation.
- Perform a `git revert` to undo the broken commit by creating a new commit, which is also a roll forward action.
- A branch policy that prevents merging until you fix the issue.

Until you complete one of these actions, avoid triggering a new run on that branch. For validation guidance, see [Validate before merging](#validate-before-merging).

## Roll forward a deployment

Rolling forward means pushing a new commit to fix the issue. The broken deployment stays live until the fix deploys, so this strategy works best when the app can tolerate degraded behavior during that time.

1. Create a fix commit on your branch. This fix can be:
   - A **hotfix** that directly addresses the issue.
   - A **`git revert <bad-commit-sha>`** that creates a new commit that undoes the bad changes. Even though `git revert` reverses the code, it's a roll forward because it produces a new commit and triggers a new deployment.

1. If the fix also requires configuration changes, update your app settings (either in `app-settings.json` or in your Bicep template) in the same commit.

1. Push the commit. Your deployment automatically builds and deploys the fix.
