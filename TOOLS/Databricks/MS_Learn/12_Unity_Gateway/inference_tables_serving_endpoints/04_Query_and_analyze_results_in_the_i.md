---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/04_Query_and_analyze_results_in_the_i"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - Query and analyze results in the inference table

[← Enable and disable inference tables](<03_Enable_and_disable_inference_table.md>) · [Inference table schema for AI Gateway (legacy) →](<05_Inference_table_schema_for_AI_Gate.md>) · section 4/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your served models are ready, all requests made to your models are logged automatically to the inference table, along with the responses. You can view the table in the UI, query the table from Databricks SQL or a notebook, or query the table using the REST API.

**To view the table in the UI:**
On the endpoint page, click the name of the inference table to open the table in Catalog Explorer.

![link to inference table name on endpoint page](<../../_media/ai_gateway_inf_tables_5c48cd_ce7b5d.png>)

**To query the table from Databricks SQL or a Databricks notebook:**
You can run code similar to the following to query the inference table.

```sql
SELECT * FROM <catalog>.<schema>.<payload_table>
```

**To join your inference table data with details about the underlying foundation model served on your endpoint:**
Foundation model details are captured in the [system.serving.served\_entities](<../../25_Administration/system_tables/_index.md>) system table.

```sql
SELECT * FROM <catalog>.<schema>.<payload_table> payload
JOIN system.serving.served_entities se on payload.served_entity_id = se.served_entity_id
```
