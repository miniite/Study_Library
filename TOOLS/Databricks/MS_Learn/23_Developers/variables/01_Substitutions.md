---
id: "TOOLS/Databricks/MS_Learn/23_Developers/variables/01_Substitutions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Substitutions and variables in Declarative Automation Bundles - Substitutions

[← overview](<_index.md>) · [Custom variables →](<02_Custom_variables.md>) · section 1/3 of [Substitutions and variables in Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about substitutions and how to define custom variables in Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use substitutions to retrieve values of settings that may change based on the context of the bundle deployment and run. For example, subsitutions can be used to refer to the values of the bundle `name`, bundle `target`, and workspace `userName` fields to construct the workspace `root_path` in the bundle configuration file:

```yaml
bundle:
  name: hello-bundle

workspace:
  root_path: /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/my-envs/${bundle.target}

targets:
  dev:
    default: true
```

If `someone@example.com` deployed this bundle, it would be deployed to the root path `/Workspace/Users/someone@example.com/.bundle/hello-bundle/my-envs/dev`.

You can also create substitutions for named resources to reference a resource's field values elsewhere in the bundle. For example, the following pipeline definition sets the pipeline's `schema` field, which you can then reference from another resource with `${resources.pipelines.my_pipeline.schema}`:

```yaml
resources:
  pipelines:
    my_pipeline:
      name: my_pipeline
      schema: pipeline_bundle_${bundle.target}
      libraries:
        - notebook:
            path: ../src/my_pipeline.ipynb

      configuration:
        bundle.sourcePath: ${workspace.file_path}/src
```

Because the pipeline's `schema` is set to `pipeline_bundle_${bundle.target}`, `${resources.pipelines.my_pipeline.schema}` resolves to `pipeline_bundle_dev` when you deploy to the `dev` target.

To determine valid substitutions, use the [bundle configuration reference](<../reference_7081ff/_index.md>), the [resource configuration reference](<../resources/_index.md>) or the schema hierarchy of corresponding objects documented in the [REST API reference](https://docs.databricks.com/api/workspace/introduction), or the output of the `bundle schema` command.

Tip

For a complete list of substitutions available for resources, see [Databricks CLI GitHub repository out.fields.txt](https://github.com/databricks/cli/blob/main/acceptance/bundle/refschema/out.fields.txt)

Here are some commonly used substitutions:

- `${bundle.name}`
- `${bundle.target} # Use this substitution instead of ${bundle.environment}`
- `${workspace.host}`
- `${workspace.current_user.domain_friendly_name}`
- `${workspace.current_user.short_name}`
- `${workspace.current_user.userName}`
- `${workspace.file_path}`
- `${workspace.root_path}`
- `${resources.jobs.<job-name>.id}`
- `${resources.models.<model-name>.name}`
- `${resources.pipelines.<pipeline-name>.name}`
