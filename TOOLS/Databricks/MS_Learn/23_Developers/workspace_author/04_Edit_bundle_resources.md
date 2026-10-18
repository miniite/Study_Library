---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_author/04_Edit_bundle_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author bundles in the workspace - Edit bundle resources

[← Add an existing resource to a bundle](<03_Add_an_existing_resource_to_a_bund.md>) · [overview ↑](<_index.md>) · section 4/4 of [Author bundles in the workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to author Declarative Automation Bundles in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can edit job and pipelines that are part of your bundle directly in the workspace UI. Changes are automatically applied to the configuration YAML for those resources in the bundle.

To edit a job or pipeline in a bundle:

1. From the **Deployments** pane of the bundle editor, click the job or pipeline in **Bundle resources** to open the job or pipeline.
2. Make changes to the job or pipeline, such as adding a notebook task or changing the pipeline schema.
3. A workspace notification appears that confirms that the edits to the job or pipeline were applied to the bundle configuration. You can click the YAML file link in the notification to view the configuration changes in the bundle editor.
4. Deploy the bundle so that the configuration changes are applied to the deployment.

Note

Editing resources is always disabled in production mode.

### Limitations

The following limitations apply to editing resources in the workspace:

- When you edit a field whose value comes from a bundle variable or substitution, the change only updates that field. It does not update the variable's definition, so other fields that reference the same variable are not affected.
- Updates to job permissions are not yet supported.
- Scheduling a pipeline or dashboard creates a job that starts the resource on a schedule, but the job and associated pipeline or dashboard aren’t linked and schedules aren’t shown in the pipelines or dashboards UI. To modify the schedule, edit the trigger in the job that was created.
