---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/clone_hms_to_uc/02_Clone_a_pipeline_with_the_Databric"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog pipeline by cloning a Hive metastore pipeline - Clone a pipeline with the Databricks REST API

[← Requirements](<01_Requirements.md>) · [Clone a pipeline from a Databricks notebook →](<03_Clone_a_pipeline_from_a_Databricks.md>) · section 2/4 of [Create a Unity Catalog pipeline by cloning a Hive metastore pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Migrate a Hive metastore pipeline to Unity Catalog with the clone a pipeline REST API, which copies source code, configuration, and streaming table checkpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc](https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example uses the `curl` command to call the `clone a pipeline` request in the Databricks REST API:

```bash
curl -X POST \
     --header "Authorization: Bearer <personal-access-token>"  \
     <databricks-instance>/api/2.0/pipelines/<pipeline-id>/clone \
     --data @clone-pipeline.json
```

Replace:

- `<personal-access-token>` with a Databricks [personal access token](<../../23_Developers/pat/_index.md>).
- `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`
- `<pipeline-id>` with the unique identifier of the Hive metastore pipeline to clone. You can find the pipeline ID in the [pipelines UI](<../monitoring_ui/_index.md>).

clone-pipeline.json:

```json
{
  "catalog": "<target-catalog-name>",
  "target": "<target-schema-name>",
  "name": "<new-pipeline-name>",
  "clone_mode": "MIGRATE_TO_UC",
  "configuration": {
    "pipelines.migration.ignoreExplicitPath": "true"
  }
}
```

Replace:

- `<target-catalog-name>` with the name of a catalog in Unity Catalog to which the new pipeline should publish. This must be an existing catalog.
- `<target-schema-name>` with the name of a schema in Unity Catalog to which the new pipeline should publish if it's different than the current schema name. This parameter is optional, and if not specified, the existing schema name is used.
- `<new-pipeline-name>` with an optional name for the new pipeline. If not specified, the new pipeline is named using the source pipeline name with `[UC]` appended.

`clone_mode` specifies the mode to use for the clone operation. `MIGRATE_TO_UC` is the only supported option.

Use the `configuration` field to specify configurations on the new pipeline. The values set here override configurations in the original pipeline.

The response from the `clone` REST API request is the pipeline ID of the new Unity Catalog pipeline.
