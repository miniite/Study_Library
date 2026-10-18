---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab/06_Promote_across_environments_with_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project - Promote across environments with targets

[← Step 4: Bind the bundle pipeline to your existing pipeline](<05_Step_4_Bind_the_bundle_pipeline_to.md>) · [Set up CI/CD →](<07_Set_up_CI_CD.md>) · section 6/7 of [Convert a pipeline into a bundle project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A bundle defines named deployment environments called *targets* in `databricks.yml`, each pointing at its own workspace, catalog, and variable values. Targets are how you promote the same pipeline through dev, staging, and production, deploying identical source code to each successive environment without editing it:

```yaml
bundle:
  name: orders_pipeline

variables:
  catalog:
    description: Unity Catalog to write to
    default: dev_catalog

targets:
  dev:
    mode: development
    default: true
    variables:
      catalog: dev_catalog

  prod:
    mode: production
    variables:
      catalog: prod_catalog
    run_as:
      service_principal_name: '12345678-90ab-cdef-1234-567890abcdef'
```

The `mode` you set on each target changes its deployment behavior:

- `mode: development` marks a target as a personal, scratch deployment. Resources get a `[dev username]` prefix and schedules are paused by default, so your work doesn't affect anyone else.
- `mode: production` disables those safety defaults. Combined with `run_as`, it lets you run the pipeline as a service principal rather than an individual's account, so runs don't break when someone leaves the team or changes roles. Azure Databricks recommends a service principal for staging and production. `service_principal_name` takes the service principal's application ID, not its display name. You can retrieve the application ID from the service principal's page in your workspace admin settings.

For the full set of mode behaviors, see [Declarative Automation Bundles deployment modes](<../../23_Developers/deployment_modes.md>) and [Specify a run identity for a Declarative Automation Bundles workflow](<../../23_Developers/run_as.md>).

To promote, deploy the *same* bundle to each target in turn, verifying at each stage:

```bash
databricks bundle validate --target prod
databricks bundle deploy --target prod
databricks bundle run orders_pipeline --target prod
```

Rather than hardcoding catalog names or source paths per environment inside your transformation code, pass the values in from the target so the same source runs unmodified everywhere. How you set them depends on your source language. Pipeline parameters apply to SQL source code only. For Python source code, use the pipeline `configuration` field and read the values with `spark.conf.get()`:

```yaml
resources:
  pipelines:
    orders_pipeline:
      name: orders-pipeline
      # For SQL source code. Reference as ${source_catalog}.
      parameters:
        source_catalog: ${var.catalog}
        source_schema: raw
      # For Python source code. Read with spark.conf.get("source_catalog").
      configuration:
        source_catalog: ${var.catalog}
        source_schema: raw
```

For more about parameterizing pipeline code, see [Use parameters with pipelines](<../parameters/_index.md>).
