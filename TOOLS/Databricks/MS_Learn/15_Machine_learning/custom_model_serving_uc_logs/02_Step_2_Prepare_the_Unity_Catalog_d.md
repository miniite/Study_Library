---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_model_serving_uc_logs/02_Step_2_Prepare_the_Unity_Catalog_d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Persist custom model serving data to Unity Catalog - Step 2: Prepare the Unity Catalog destination

[← Requirements + Step 1: Instrument your model code](<01_Requirements_Step_1_Instrument_you.md>) · [Step 3: Enable endpoint telemetry →](<03_Step_3_Enable_endpoint_telemetry.md>) · section 2/5 of [Persist custom model serving data to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Configure endpoint telemetry for Databricks Custom Model Serving endpoints to persist logs, traces, and metrics to Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before creating your endpoint, ensure you have a catalog and schema ready to receive the telemetry data. Azure Databricks automatically creates the necessary tables in this schema if they do not already exist.

1. In Catalog Explorer, navigate to the catalog and schema you want to use (for example, `my_catalog.observability`).
2. If you do not already have a destination schema or catalog, [create a schema](<../../06_Data_guides/create_schema.md>) or [catalog](<../../06_Data_guides/create_catalog/_index.md>)) to hold the telemetry tables. For example:

   ```sql
   CREATE CATALOG IF NOT EXISTS my_catalog;
   CREATE SCHEMA IF NOT EXISTS my_catalog.observability;
   ```
3. Make sure the identity enabling telemetry has the `USE CATALOG`, `USE SCHEMA`, `CREATE TABLE`, and `MODIFY` privileges on the destination catalog and schema. These privileges are required so that Azure Databricks can automatically create and write to the telemetry tables. You can also, [grant the privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>), for example:

   ```sql
   GRANT USE CATALOG ON CATALOG my_catalog TO `<principal>`;
   GRANT USE SCHEMA, CREATE TABLE, MODIFY ON SCHEMA my_catalog.observability TO `<principal>`;
   ```
