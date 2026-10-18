---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates/01_Create_a_bundle_using_a_template"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates - Create a bundle using a template

[← overview](<_index.md>) · [Default bundle templates →](<02_Default_bundle_templates.md>) · section 1/10 of [Declarative Automation Bundles project templates](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a Azure Databricks bundle template to create your bundle, use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) `bundle init` command, specifying the name of the template to use, or select an available template when creating a bundle in the workspace. See [Create a bundle](<../workspace_author/_index.md>).

For example, the following command creates a bundle using the default Python bundle template:

```sh
databricks bundle init default-python
```

To use a custom bundle template, pass the local path or remote URL of the template to the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) `bundle init` command.

For example, the following command uses the `dab-container-template` template created in the [Custom Bundle Template Tutorial](<../template_tutorial.md>):

```sh
databricks bundle init /projects/my-custom-bundle-templates/dab-container-template
```

If you do not specify a template, the `bundle init` command prompts with the set of available default templates from which you can choose.
