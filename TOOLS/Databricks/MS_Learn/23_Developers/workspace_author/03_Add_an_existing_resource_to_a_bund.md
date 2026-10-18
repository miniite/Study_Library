---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_author/03_Add_an_existing_resource_to_a_bund"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author bundles in the workspace - Add an existing resource to a bundle

[← Add new files to a bundle](<02_Add_new_files_to_a_bundle.md>) · [Edit bundle resources →](<04_Edit_bundle_resources.md>) · section 3/4 of [Author bundles in the workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to author Declarative Automation Bundles in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can add existing resources to your bundle using the workspace UI or by adding resource configuration to your bundle.

### Use the bundle workspace UI

To add an existing job, pipeline, or dashboard to a bundle:

1. Navigate to the bundle folder in the workspace where you want to add a resource.

   Tip

   If you have previously opened the bundle in the editor in the workspace, it appears as a space. See [Spaces](<../../05_Workspace_UI/workspace_browser.md#context>).
2. To the right of the bundle name, click **Open in editor** to navigate to the bundle editor view.
3. Click the deployment icon for the bundle to switch to the **Deployments** panel.
4. In the **Bundle resources** section, click **Add**, then click **Add existing job**, **Add existing pipeline**, or **Add existing dashboard**.

   ![Add existing job, pipeline, or dashboard](<../../_media/existing_definition_014797_026e17.png>)
5. In the **Add existing ...** dialog, select the existing resource from the drop down.
6. When you add an existing resource to a bundle, Databricks creates a definition in a bundle configuration file for this resource. Because you can modify this definition in the bundle, the resource defined in the bundle can diverge from the resource used to create it.

   Choose an option for how to handle updates to the bundle resource configuration:

   - **Update on production deploys**: The existing resource becomes linked to the resource in the bundle, and any changes you make to the resource in the bundle are applied to the existing resource when you deploy to the `prod` target.
   - **Update on development deploys**: The existing resource becomes linked to the resource in the bundle, and any changes you make to the resource in the bundle are applied to the existing resource when you deploy to the `dev` target.
   - **(Advanced) Don't update**: The existing resource is not linked to the bundle. Changes made to the resource in the bundle are never applied to the existing resource. Instead, a copy is created. For more information about binding bundle resources to their corresponding workspace resource, see [databricks bundle deployment bind](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#databricks-bundle-deployment-bind).
7. Click **Add ...** to add the existing resource to the bundle.

### Add bundle configuration

An existing resource can also be added to your bundle by defining bundle configuration to include it in your bundle deployment. The following example adds an existing pipeline to a bundle.

Assuming you have a pipeline named `taxifilter` that runs the `taxifilter.ipynb` notebook in your shared workspace:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Pipelines** and **Owned by me** filters.
3. Select the existing `taxifilter` pipeline.
4. In the pipeline page, click the kebab to the left of the **Development** deployment mode button. Then click **View settings YAML**.
5. Click the copy icon to copy the bundle configuration for the pipeline.
6. Navigate to your bundle in **Workspace**.
7. Click the deployment icon for the bundle to switch to the **Deployments** panel.
8. In the **Bundle resources** section, click **Add**, then **New pipeline definition**.

   Note

   If you instead see a **New ETL pipeline** menu item, then you have the [Lakeflow Pipelines Editor](<../../07_Data_Engineering/multi_file_editor/_index.md>) enabled. To add an ETL pipeline to a bundle, see [Create a source-controlled pipeline](<../../07_Data_Engineering/source_controlled/_index.md>).
9. Type `taxifilter` into the **Pipeline name** field of the **Add pipeline to existing bundle** dialog. Click **Create**.
10. Paste the configuration for the existing pipeline into the file. This example pipeline is defined to run the `taxifilter` notebook:

    ```yaml
    resources:
      pipelines:
        taxifilter:
          name: taxifilter
          catalog: main
          libraries:
            - notebook:
                path: /Workspace/Shared/taxifilter.ipynb
          target: taxifilter_${bundle.environment}
    ```

You can now deploy the bundle, then run the pipeline resource through the UI.
