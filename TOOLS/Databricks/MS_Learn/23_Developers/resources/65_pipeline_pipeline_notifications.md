---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/65_pipeline_pipeline_notifications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - pipeline - pipeline.notifications

[← pipeline - pipeline.libraries](<64_pipeline_pipeline_libraries.md>) · [postgres\_branch →](<66_postgres_branch.md>) · section 65/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 65/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

The notification settings for this pipeline. Each item in the sequence is a notification configuration.

| Key | Type | Description |
| --- | --- | --- |
| `alerts` | Sequence | A list of alerts that trigger notifications. Valid values include `on-update-success`, `on-update-failure`, `on-update-fatal-failure`, `on-flow-failure`. |
| `email_recipients` | Sequence | A list of email addresses to notify when a configured alert is triggered. |

#### Example

The following example defines a pipeline with the resource key `hello-pipeline`:

```yaml
resources:
  pipelines:
    hello-pipeline:
      name: hello-pipeline
      clusters:
        - label: default
          num_workers: 1
      development: true
      continuous: false
      channel: CURRENT
      edition: CORE
      photon: false
      libraries:
        - notebook:
            path: ./pipeline.py
```

For additional pipeline configuration examples, see [Pipeline configuration](<../examples_aa3d9c/_index.md>).
