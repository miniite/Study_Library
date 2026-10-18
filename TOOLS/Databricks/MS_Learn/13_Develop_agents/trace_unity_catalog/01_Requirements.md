---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/trace_unity_catalog/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store OpenTelemetry traces in Unity Catalog - Requirements

[← overview](<_index.md>) · [Setup: Create an experiment with a Unity Catalog trace location →](<02_Setup_Create_an_experiment_with_a.md>) · section 1/5 of [Store OpenTelemetry traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Store and manage OpenTelemetry traces in Unity Catalog tables for scalable trace data storage and querying.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Unity Catalog-enabled workspace.
- A [Databricks SQL warehouse](<../../18_Compute/sql_warehouse.md>) with `CAN USE` permissions. Save the warehouse ID for later reference.
- A workspace in a supported region. See [Features with limited regional availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).
- MLflow Python library version 3.14 or later installed in your environment:

  ```bash
  pip install mlflow[databricks]>=3.14.0 --upgrade --force-reinstall
  ```

  If you install or upgrade MLflow in a running notebook, detach and re-attach the notebook to restart the Python process so the upgraded packages load. If you skip this, the previously loaded packages stay in memory and the setup code in the next section can fail with an import error such as `cannot import name 'Sentinel' from 'typing_extensions'`.
- Permissions to create the catalog and schema used to store the traces in Unity Catalog.

Note

`ALL_PRIVILEGES` is not sufficient for Unity Catalog trace tables. Grant `MODIFY` and `SELECT` explicitly.
