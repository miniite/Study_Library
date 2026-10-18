---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate_resources/04_Bind_a_resource_to_its_remote_coun"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing resources to a bundle - Bind a resource to its remote counterpart

[← Retrieve an existing pipeline definition using the UI](<03_Retrieve_an_existing_pipeline_defi.md>) · [Migrate a resource that exists in two workspaces →](<05_Migrate_a_resource_that_exists_in.md>) · section 4/5 of [Migrate existing resources to a bundle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to generate bundle resource configuration for an existing resource, such as a job or pipeline, add it to a bundle and bind to the existing resource in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Typically after you have added a resource to your bundle, you will want to ensure the resource in your bundle and the existing resource in the workspace stay in sync. The `bundle deployment bind` command allows you to link them. If you bind a resource, the linked Azure Databricks resource in the workspace is updated based on the configuration defined in the bundle on the next `bundle deploy`.

For more information about `bundle deployment bind` and details about resource support, see [databricks bundle deployment bind](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#bind).

The following command binds the resource `hello_job` to its remote counterpart in the workspace. It prompts with a confirmation to ensure that updates to the job configuration in the bundle should be applied to the corresponding remote job when the bundle is next deployed.

```bash
databricks bundle deployment bind hello_job 6565621249
```

To remove the link between a bundle resource and its counterpart in the workspace, use `bundle deployment unbind`. See [databricks bundle deployment unbind](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#unbind).

```bash
databricks bundle deployment unbind hello_job
```
