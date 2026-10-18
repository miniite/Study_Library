---
id: "TOOLS/Databricks/MS_Learn/23_Developers/work_tasks/06_Step_6_Destroy_the_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Declarative Automation Bundles - Step 6: Destroy the bundle

[← Step 5: Run the bundle](<05_Step_5_Run_the_bundle.md>) · [overview ↑](<_index.md>) · section 6/6 of [Develop Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about the steps for creating and managing Declarative Automation Bundles. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Destroying a bundle permanently deletes a bundle's previously-deployed jobs, pipelines, and artifacts. This action can't be undone.

If you're finished with your bundle and want to delete jobs, pipelines, and artifacts that were previously-deployed, run the `bundle destroy` command from the bundle root. This command deletes all previously-deployed jobs, pipelines, and artifacts that are defined in the bundle configuration files. See [databricks bundle destroy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#destroy).

```bash
databricks bundle destroy
```

By default, you are prompted to confirm permanent deletion of the previously-deployed jobs, pipelines, and artifacts. To skip these prompts and perform automatic permanent deletion, add the `--auto-approve` option to the `bundle destroy` command.
