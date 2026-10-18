---
id: "TOOLS/Databricks/MS_Learn/25_Administration/budget_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/usage/budget-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Attribute usage with serverless usage policies

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/budget-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use serverless usage policies to enforce cost attribution tags for serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/usage/budget-policies](https://learn.microsoft.com/en-us/azure/databricks/admin/usage/budget-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page explains how to use serverless usage policies to add cost attribution tags on serverless compute workloads.

Serverless usage policies consist of tags that are applied to any serverless compute activity incurred by a user assigned to the policy. The tags are logged in your billing records, allowing you to attribute serverless usage to specific budgets. For more on creating budgets, see [Create and monitor budgets](<budgets/_index.md>).

## Serverless usage policy permissions

You must be a workspace admin to create serverless usage policies. Non-admins can manage policies if they are assigned **Serverless usage policy: Manager** permissions.

Workspace admins can manage and view serverless usage policies they created or the ones they have explicit permissions on. To view and manage all policies for a given account, the workspace admin must additionally have the **Billing admin** account-level role. This role is [assigned in the account console](<users/_index.md>).

By default, new policies can only be accessed by the policy creator and users with the billing admin role.

Because serverless usage policies are account-level resource objects, managers can manage policies from any workspace they have access to. To view all policies, including policies bound to other workspaces, unselect the **Usable in current workspace** filter in the policies list. You can only view policies that you have permission to view.

## Create a serverless usage policy

Serverless usage policies are managed in your workspace admin settings. To create a new serverless usage policy:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Click **Compute**.
3. Next to **Serverless usage policies**, click **Manage**.
4. Click **Create**.
5. Add a name and select which workspaces the policy is available in. If you don't specify any workspaces, the policy will be available in every workspace in your account.
6. Add the custom tags you want to apply to the policy then click **Create**.

![Create serverless usage policy UI](<../_media/usage_policy_ui_0efd06_51a9c1.png>)

## Manage serverless usage policy permissions

There are two types of permissions you can grant on your serverless usage policies:

- **User**: A serverless usage policy user can select the policy when they create a notebook, job, pipeline, or serving endpoint.
- **Manager**: Managers can use the serverless usage policy, but can also edit the policy's definitions and permissions. Any user in your workspace can be given the manager permissions.

If a user is only assigned a single policy, then that policy is automatically applied to the user's newly created resources. If a user is assigned multiple policies, they must select the appropriate policy when they create a new serverless notebook, job, pipeline, serving endpoint, or app. If a user doesn't select a policy, the setting defaults to whichever policy comes first alphabetically.

### Assign permissions on a policy

To assign permissions on a serverless usage policy:

1. On the policy's page, click the **Permissions** tab.
2. Click **Grant access**.
3. Select the user, group, or service principal you want to assign the policy to.
4. Under **Role**, select the role(s) you want to give the user.
5. To continue adding identities to the policy, click **Add another**.
6. Click **Save**.

## Update a serverless usage policy

To update an existing serverless usage policy's name or tags:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Click **Compute**.
3. Next to **Serverless usage policies**, click **Manage**.
4. Select the serverless usage policy you want to update, then click **Edit**.
5. Make the updates then click **Save**.

Policy changes are only applied to usage initiated after the policy update. They are not applied to currently running serverless usage.

## Analyze serverless usage policy tags in the billing records

After a policy is applied to a notebook, job, Lakeflow pipeline, or app, any tags contained in the policy propagate to your `system.billing.usage` system table in the `custom_tags` column.

Note

Serverless usage policy tags also propagate to the billing records emitted to Azure cost analysis.

If a notebook is run as part of a job, only the job's serverless usage policy is applied to the usage record.

## Where to select the serverless usage policy

Users assigned to multiple serverless usage policies must select the appropriate policy whenever they create a new notebook, job, pipeline, model serving endpoint, or app.

- **Notebook**: Users can select the serverless usage policy in the compute drop-down menu > **More…** or the **Environment** side panel. See [Select a serverless usage policy](<../18_Compute/dependencies/_index.md>).
- **Job**: Users select the serverless usage policy in the **Job details** section. See [Select a serverless usage policy](<../07_Data_Engineering/run_serverless_jobs/_index.md>).
- **Pipeline**: Users select the serverless usage policy when they create or edit the pipeline. See [Configure a serverless pipeline](<../07_Data_Engineering/serverless.md>).
- **Serving endpoints**: Users select the serverless usage policy when they create or edit the model serving endpoint. See [Add a serverless usage policy for a model serving endpoint](<../15_Machine_learning/manage_serving_endpoints/_index.md>).
- **Lakebase Autoscaling**: Users select the serverless usage policy when they create or edit a project. See [General settings](<../08_Lakebase_Postgres/manage_projects.md#general>).
- **App**: Users select the serverless usage policy when they create or edit Databricks Apps. See [Logging and Monitoring for Databricks Apps](<../19_Apps/monitor/_index.md>).

## Known limitations

Serverless usage policies have the following limitations:

- Existing notebooks, jobs, and Lakeflow pipelines are not automatically assigned policies after their owners are granted access to a policy. To add a serverless usage policy to an existing asset, you must manually update the asset's serverless usage policy setting in the UI.
- When creating a scheduled notebook job from the notebook page, the notebook's serverless usage policy defaults back to the first available policy by alphabetical order.
- Policy IDs stored with an asset remain even if the policy is deleted. These policies do not apply any tags.
- Updates to serverless usage policy tags are reflected on any serverless usage initiated after the change to the policy. For example, if a job is running while a serverless usage policy is updated, the update does not take effect for the existing job run. The next job run uses the updated tags.
- Git repo integration does not have repo-configurable serverless usage policies, the serverless usage policy defaults to the user's last chosen policy.
- Serverless usage policies do not apply tags to classic compute resources.
- Tags inherited from serverless usage policies do not appear on the [Jobs list UI](<../07_Data_Engineering/monitor/_index.md>).
- Updates to tags won't be reflected in new pipeline updates if the pipeline is in **Development** mode. The changes take 24 hours to propagate.
- Pipelines triggered by jobs do not inherit the job's serverless usage policy. Users must set the pipeline's policy.
