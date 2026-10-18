---
id: "TOOLS/Databricks/MS_Learn/23_Developers/work_tasks/05_Step_5_Run_the_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Declarative Automation Bundles - Step 5: Run the bundle

[← Step 4: Deploy the bundle](<04_Step_4_Deploy_the_bundle.md>) · [Step 6: Destroy the bundle →](<06_Step_6_Destroy_the_bundle.md>) · section 5/6 of [Develop Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about the steps for creating and managing Declarative Automation Bundles. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run a specific job or pipeline, run the `bundle run` command from the bundle root, specifying the job or pipeline key declared within the bundle configuration files, as described in [databricks bundle run](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#run). The resource key is the top-level element of the resource's YAML block. If you do not specify a job or pipeline key, you are prompted to select a resource to run from a list of available resources. If the `-t` option is not specified, the default target as declared within the bundle configuration files is used. For example, to run a job with the key `hello_job` within the context of the default target:

```bash
databricks bundle run hello_job
```

To run a job with a key `hello_job` within the context of a target declared with the name `dev`:

```bash
databricks bundle run -t dev hello_job
```
