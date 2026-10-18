---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_model_serving_uc_logs/03_Step_3_Enable_endpoint_telemetry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Persist custom model serving data to Unity Catalog - Step 3: Enable endpoint telemetry

[← Step 2: Prepare the Unity Catalog destination](<02_Step_2_Prepare_the_Unity_Catalog_d.md>) · [Step 4: Verify and query telemetry data →](<04_Step_4_Verify_and_query_telemetry.md>) · section 3/5 of [Persist custom model serving data to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Configure endpoint telemetry for Databricks Custom Model Serving endpoints to persist logs, traces, and metrics to Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable telemetry when creating a new endpoint or add it to an existing one.

### New endpoint

To enable telemetry in the UI:

1. Navigate to **Serving** in the left sidebar.
2. Click **Create serving endpoint**.
3. Expand **Advanced options**, go to the **AI Gateway** section, and select **Enable inference tables and telemetry**.
4. **Unity Catalog location**: Select the destination **Catalog** and **Schema** prepared in step 2.
5. (Optional) **Table prefix**: Enter a prefix for the generated tables. If left blank, there is no prefix. The tables are named `<prefix>_otel_logs`, `<prefix>_otel_spans`, and `<prefix>_otel_metrics`.
6. Complete the rest of the endpoint configuration (Model selection, Compute settings) and click **Create**.

To do this with the API:

![Brackets square icon.](<../../_media/bracketssquareicon_839c8a_dbd622.svg>) **Enable telemetry using the API**

```bash
curl -X POST -H "Authorization: Bearer <your-token>" \
https://<workspace-url>/api/2.0/serving-endpoints \
-d '{
  "name": "my-custom-logging-endpoint",
  "config": {
    "served_entities": [
      {
        "name": "my-model",
        "entity_name": "my-model",
        "entity_version": "1",
        "workload_size": "Small",
        "scale_to_zero_enabled": true
      }
    ]
  },
  "telemetry_config": {
    "table_names": {
      "logs_table": "my_catalog.observability.custom_endpoint_logs",
      "metrics_table": "my_catalog.observability.custom_endpoint_metrics",
      "traces_table": "my_catalog.observability.custom_endpoint_spans"
    },
    "inference_table_config": {
      "sampling_fraction": 0.1
    }
  }
}'
```

`inference_table_config.sampling_fraction` is optional and controls the fraction of requests logged to the inference table (a value between 0 and 1; the default is 1, which logs all requests). Set it only alongside `table_names` in the same `telemetry_config`. The `sampling_fraction` parameter adjusts the inference table selected by `table_names` and has no effect on its own. For details on sampling behavior, see [Payload sampling](<../../12_Unity_Gateway/inference_tables_serving_endpoints/07_Fast_inference_table_for_custom_mo.md#sampling>).

### Existing endpoint

Note

Updating triggers a new deployment. Changes take effect once the deployment completes.

To enable telemetry in the UI:

1. From the endpoint view page, in the **AI Gateway** section, click **Edit AI Gateway**, then select **Enable inference tables and telemetry**.
2. **Unity Catalog location**: Select the destination **Catalog** and **Schema** prepared in step 2.
3. (Optional) **Table prefix**: Enter a prefix for the generated tables. If left blank, there is no prefix. The tables are named `<prefix>_otel_logs`, `<prefix>_otel_spans`, and `<prefix>_otel_metrics`.
4. Click **Update**.
