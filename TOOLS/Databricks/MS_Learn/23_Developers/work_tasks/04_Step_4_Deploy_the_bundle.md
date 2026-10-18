---
id: "TOOLS/Databricks/MS_Learn/23_Developers/work_tasks/04_Step_4_Deploy_the_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Declarative Automation Bundles - Step 4: Deploy the bundle

[← Step 2: Populate the bundle configuration files](<03_Step_2_Populate_the_bundle_configu.md>) · [Step 5: Run the bundle →](<05_Step_5_Run_the_bundle.md>) · section 4/6 of [Develop Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about the steps for creating and managing Declarative Automation Bundles. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you deploy the bundle, make sure that the remote workspace has workspace files enabled. See [What are workspace files?](<../../06_Data_guides/workspace.md>).

To deploy a bundle to a remote workspace, run the `bundle deploy` command from the bundle root as described in [databricks bundle deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#deploy). The Databricks CLI deploys to the target workspace that is declared within the bundle configuration files. See [targets](<../reference_7081ff/12_targets.md#targets>).

```bash
databricks bundle deploy
```

A bundle's unique identity is defined by its name, target, and the identity of the deployer. If these attributes are identical across different bundles, deployment of these bundles will interfere with one another. See [databricks bundle deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#deploy) for additional details.

Tip

You can run `databricks bundle` commands outside of the bundle root by setting the `DATABRICKS_BUNDLE_ROOT` environment variable. (The legacy `BUNDLE_ROOT` variable is still accepted for backwards compatibility.) If this environment variable is not set, `databricks bundle` commands attempt to find the bundle root by searching within the current working directory.
