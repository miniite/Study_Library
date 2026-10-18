---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/clone_hms_to_uc/03_Clone_a_pipeline_from_a_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog pipeline by cloning a Hive metastore pipeline - Clone a pipeline from a Databricks notebook

[← Clone a pipeline with the Databricks REST API](<02_Clone_a_pipeline_with_the_Databric.md>) · [Limitations →](<04_Limitations.md>) · section 3/4 of [Create a Unity Catalog pipeline by cloning a Hive metastore pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Migrate a Hive metastore pipeline to Unity Catalog with the clone a pipeline REST API, which copies source code, configuration, and streaming table checkpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc](https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example calls the `create a pipeline` request from a Python script. You can use a Databricks notebook to run this script:

1. Create a new notebook for the script. See [Create a notebook](<../../20_Notebooks/notebooks_manage.md#create-notebook>).
2. Copy the following Python script into the first cell of the notebook.
3. Update the placeholder values in the script by replacing:
   - `<databricks-instance>` with the Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`
   - `<pipeline-id>` with the unique identifier of the Hive metastore pipeline to clone. You can find the pipeline ID in the [pipelines UI](<../monitoring_ui/_index.md>).
   - `<target-catalog-name>` with the name of a catalog in Unity Catalog to which the new pipeline should publish. This must be an existing catalog.
   - `<target-schema-name>` with the name of a schema in Unity Catalog to which the new pipeline should publish if it's different than the current schema name. This parameter is optional, and if not specified, the existing schema name is used.
   - `<new-pipeline-name>` with an optional name for the new pipeline. If not specified, the new pipeline is named using the source pipeline name with `[UC]` appended.
4. Run the script. See [Run Databricks notebooks](<../../20_Notebooks/run_notebook.md>).

```python
import requests

# Your Databricks workspace URL, with no trailing spaces
WORKSPACE = "<databricks-instance>"

# The pipeline ID of the Hive metastore pipeline to clone
SOURCE_PIPELINE_ID = "<pipeline-id>"
# The target catalog name in Unity Catalog
TARGET_CATALOG = "<target-catalog-name>"
# (Optional) The name of a target schema in Unity Catalog. If empty, the same schema name as the Hive metastore pipeline is used
TARGET_SCHEMA = "<target-schema-name>"
# (Optional) The name of the new pipeline. If empty, the following is used for the new pipeline name: f"{originalPipelineName} [UC]"
CLONED_PIPELINE_NAME = "<new-pipeline-name>"

# This is the only supported clone mode
CLONE_MODE = "MIGRATE_TO_UC"

# Specify override configurations
OVERRIDE_CONFIGS = {"pipelines.migration.ignoreExplicitPath": "true"}

def get_token():
    ctx = dbutils.notebook.entry_point.getDbutils().notebook().getContext()
    return getattr(ctx, "apiToken")().get()

def check_source_pipeline_exists():
    data = requests.get(
        f"{WORKSPACE}/api/2.0/pipelines/{SOURCE_PIPELINE_ID}",
        headers={"Authorization": f"Bearer {get_token()}"},
    )

    assert data.json()["pipeline_id"] == SOURCE_PIPELINE_ID, "The provided source pipeline does not exist!"

def request_pipeline_clone():
    payload = {
      "catalog": TARGET_CATALOG,
      "clone_mode": CLONE_MODE,
    }
    if TARGET_SCHEMA != "":
      payload["target"] = TARGET_SCHEMA
    if CLONED_PIPELINE_NAME != "":
      payload["name"] = CLONED_PIPELINE_NAME
    if OVERRIDE_CONFIGS:
      payload["configuration"] = OVERRIDE_CONFIGS

    data = requests.post(
        f"{WORKSPACE}/api/2.0/pipelines/{SOURCE_PIPELINE_ID}/clone",
        headers={"Authorization": f"Bearer {get_token()}"},
        json=payload,
    )
    response = data.json()
    return response

check_source_pipeline_exists()
request_pipeline_clone()
```
