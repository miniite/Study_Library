---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates/04_Custom_bundle_templates_Template_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates - Custom bundle templates - Template project structure

[← Custom bundle templates](<03_Custom_bundle_templates.md>) · [Custom bundle templates - Template schema →](<05_Custom_bundle_templates_Template_s.md>) · section 4/10 of [Declarative Automation Bundles project templates](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

At a minimum, a bundle template project must have:

- A `databricks_template_schema.json` file at the project root that defines one user-prompt property for the bundle project name. See [Template schema](#schema).
- A `databricks.yml.tmpl` file located in a `template` folder that defines configuration for any bundles created with the template. If your `databricks.yml.tmpl` file references any additional `*.yml.tmpl` configuration templates, specify the location of these in the `include` mapping. See [Configuration templates](#yml).

In addition, the folder structure and included files of the bundle template project `template` folder is mirrored by bundles created with the template. For example, if you want the template to generate a bundle with a simple notebook in the `src` folder and a job definition that runs the notebook in the `resources` folder, you would organize your template project like this:

```
basic-bundle-template
  ├── databricks_template_schema.json
  └── template
      └── {{.project_name}}
          ├── databricks.yml.tmpl
          ├── resources
          │   └── {{.project_name}}_job.yml.tmpl
          └── src
              └── simple_notebook.ipynb
```

Tip

The project folder name and the name of the job definition file in this bundle template use a template variable. For information about template helpers and variables, see [Template helpers and variables](#helpers).
