---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates

**Learn page, split into 10 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) describe Databricks resources such as jobs, pipelines, and notebooks as source files, allow you to include metadata alongside these source files to provision infrastructure and other resources, and provide an end-to-end definition of a project, all packaged as a single deployable project. See [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

Bundle templates enable users to create bundles in a consistent, repeatable way, by establishing folder structures, build steps and tasks, tests, and other DevOps infrastructure-as-code (IaC) attributes common across a deployment pipeline.

For example, if you routinely run jobs that require custom packages with a time-consuming compilation step upon installation, you can speed up your development loop by creating a bundle template that specifies a custom container environment.

Databricks provides a set of [default bundle templates](#default-templates), but you can also create [custom bundle templates](#custom-templates). Users can then initialize bundles using the [bundle init command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#init), specifying a default template or your custom template.

## Sections (read in order)

1. [Create a bundle using a template](<01_Create_a_bundle_using_a_template.md>)
2. [Default bundle templates](<02_Default_bundle_templates.md>)
3. [Custom bundle templates](<03_Custom_bundle_templates.md>)
4. [Custom bundle templates - Template project structure](<04_Custom_bundle_templates_Template_p.md>)
5. [Custom bundle templates - Template schema](<05_Custom_bundle_templates_Template_s.md>)
6. [Custom bundle templates - Configuration templates](<06_Custom_bundle_templates_Configurat.md>)
7. [Custom bundle templates - Template helpers and variables](<07_Custom_bundle_templates_Template_h.md>)
8. [Custom bundle templates - Test the bundle template](<08_Custom_bundle_templates_Test_the_b.md>)
9. [Custom bundle templates - Share a custom template](<09_Custom_bundle_templates_Share_a_cu.md>)
10. [Next steps](<10_Next_steps.md>)
