---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_deploy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy bundles and run workflows from the workspace

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-deploy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to deploy and run Declarative Automation Bundles from the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Assets that are part of your Declarative Automation Bundles can be created and modified from a local development environment or the workspace, but in order for the changes to be synchronized with the corresponding Databricks resources, bundles must be deployed. Bundles have unique identities in a workspace, so regardless of whether a bundle is deployed from a local machine or the workspace, bundle assets are not duplicated.

For requirements for using bundles in the workspace, see [Declarative Automation Bundles in the workspace requirements](<workspace.md#requirements>).

For more information about bundles, see [What are Declarative Automation Bundles?](<bundles_ac2b9f.md>).

## Deploy a bundle

To deploy a bundle from the workspace:

1. Navigate to the bundle in the workspace and click a bundle configuration YAML file, such as `databricks.yml`.
2. Click the deployments icon.
3. In the **Deployments** pane, choose a target. Targets are defined in the `targets` mapping of the bundle’s `databricks.yml`. See [Declarative Automation Bundles deployment modes](<deployment_modes.md>).

   ![Choose target deployment](<../_media/target_deployment_c2ac38_12a946.png>)
4. Click **Deploy**. The bundle is validated and details of the validation appear in a dialog.
5. Review the deployment details in this **Deploy to dev** confirmation dialog, then click **Deploy**.

   ![Deploy to dev dialog](<../_media/dev_deploy_1c4db9_dcb631.png>)

   Important

   Deploying bundles and running bundle resources executes code as the current user. Make sure that you trust the code in the bundle, including YAML, which can contain configuration settings that run commands.

The status of the deployment is output to the **Project output** window. When the deployment completes, the deployed bundle resources are listed in the **Bundle resources** pane.

### Edit and deploy dashboards

Dashboards in a bundle can be edited, but to publish changes you must re-deploy the bundle. To update a dashboard in a bundle:

1. From the **Deployments** pane of the bundle editor, click a dashboard in **Bundle resources** to open the dashboard.

   ![Click a dashboard in bundle resources](<../_media/dashboard_resource_d9f231_bcb992.png>)
2. Click **Edit draft** to open the dashboard editor.

   ![Edit a bundle dashboard](<../_media/dashboard_edit_94d020_2ed475.png>)
3. Make changes to the dashboard.
4. Click **Deploy** to publish the dashboard changes to the bundle. All resources in the bundle are redeployed, including the dashboard.

   ![Deploy a dashboard in a bundle](<../_media/dashboard_deploy_9ab641_e34fdc.png>)
5. Click **View deployed** to verify your changes in the deployed version.

To schedule dashboard updates in production, use a scheduled job with a dashboard task. See [Run jobs on a schedule](<../07_Data_Engineering/scheduled.md>) and [Dashboard task for jobs](<../07_Data_Engineering/dashboard.md>).

Note

Editing resources is always disabled in production mode.

### Source-linked deployments

By default, when you deploy a bundle to a development target through the workspace, resources created during deployment reference source files in the workspace instead of their workspace copies. File synchronization to `${workspace.file_path}` is skipped. If you delete a bundle, only the resources defined in the bundle are deleted; the files remain.

To disable this behavior, in your bundle `databricks.yml` configuration file, set the `source_linked_deployment` deployment mode preset to `false`.

Important

Source-linked deployments are only applicable for Declarative Automation Bundles in the workspace. The `source_linked_deployment` preset is ignored if you deploy a bundle using the Databricks CLI `databricks bundle deploy` command.

```yaml
targets:
  # Disable source_linked_deployment in dev
  dev:
    mode: development
    presets:
      source_linked_deployment: false
```

For more information about deployment modes, see [Declarative Automation Bundles deployment modes](<deployment_modes.md>).

## Run a workflow in a bundle

You can trigger a run of a resource defined in a bundle after the bundle has been successfully deployed:

1. Navigate to the bundle in the workspace and click a bundle configuration YAML file, such as `databricks.yml`.
2. Click the deployments icon.

   ![Deployments icon](<../_media/deployment_icon_fb974c_cf6941.png>)
3. In the **Bundle resources** pane, click the run (play) icon associated with any resource to run it.

   ![List deployed resources](<../_media/deployed_resources_d4c6fe_3c5713.png>)

   If a resource is disabled and does not have a run icon, it has not yet been deployed. Deploy the bundle before attempting to run the resource. See [Deploy a bundle](#deploy).

## Collaborate, review, and deploy to production

Declarative Automation Bundles in the workspace allows you to customize permissions to modify, deploy, and run the bundle for easy collaboration and troubleshooting. Databricks recommends collaborating on your bundle through Git, but for simple troubleshooting, you can share a bundle with your collaborators in the Databricks workspace. Navigate to the bundle project view and click **Share**. Bundles inherit the permissions of their parent Git folder, so sharing a bundle applies the changes to the parent Git folder.

When you have finished collaboration and testing of your bundle in **dev**, change the target deployment to **prod** to deploy to the current workspace.

Note

If a user does not have access to a production workspace they cannot deploy to that workspace. In addition, deploying bundles across different workspaces is not supported when you use the UI to deploy bundles.

Define a different production workspace for your automated deployments in the `databricks.yml` configuration file. See [workspace](<reference_7081ff/14_workspace.md#workspace>).
