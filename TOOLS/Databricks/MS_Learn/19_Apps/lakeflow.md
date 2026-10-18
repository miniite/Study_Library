---
id: "TOOLS/Databricks/MS_Learn/19_Apps/lakeflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/lakeflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add a Lakeflow Jobs resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/lakeflow)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains how to add a Lakeflow Job as a Databricks Apps resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/lakeflow](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/lakeflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add [Lakeflow Jobs](<../07_Data_Engineering/jobs.md>) as Databricks Apps resources so your app can trigger, monitor, and manage workflow automation. Lakeflow Jobs provide orchestration for data processing workloads, allowing you to coordinate and run multiple tasks as part of larger workflows within your app.

## Add a job resource

Before you add a job as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **Job**.
2. Choose a Lakeflow Job from the available jobs in your workspace.
3. Select the appropriate permission level for your app:
   - **Can view:** Grants the app permission to view job details, run history, and status. Use this for monitoring-only applications.
   - **Can manage run:** Grants the app permission to trigger and cancel job runs.
   - **Can manage:** Grants the app full administrative access to the job, including editing job configuration, tasks, and scheduling.
4. (Optional) Specify a custom resource key, which is how you reference the job in your app configuration. The default key is `job`.

When you add a job resource, the app's service principal gains the specified permissions on the selected job, so your app can interact with the workflow based on the granted access level.

## Environment variables

When you deploy an app with a Lakeflow Jobs resource, Azure Databricks exposes the job ID through environment variables that you can reference using the `valueFrom` field.

For more information, see [Use environment variables to access resources](<environment_variables.md#access-resources>).

## Remove a job resource

When you remove a Lakeflow Jobs resource from an app, the app's service principal loses access to the job. The job itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

Any ongoing job runs initiated by the app continue to completion, but the app can no longer trigger new runs or access job details.

## Best practices

Consider the following when you work with Lakeflow Jobs resources:

- Grant minimal permissions. Use `Can view` for monitoring applications, `Can manage run` for workflow orchestration, and `Can manage` only when your app needs to modify job configurations.
- Implement proper error handling and retry logic in your app when triggering job runs, as jobs might fail due to resource constraints or data issues.
- Consider the dependencies between your app and the job workflows. Communicate critical job failures to your app users.
- Use job parameters to make your workflows configurable and reusable across different app environments.
