---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/cost_management/01_How_Feature_Store_is_billed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Store cost management - How Feature Store is billed

[← overview](<_index.md>) · [Attribute costs with tags and serverless usage policies →](<02_Attribute_costs_with_tags_and_serv.md>) · section 1/4 of [Feature Store cost management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how Feature Store charges for materialization, feature serving, and online stores, and how to monitor and optimize those costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Feature materialization

When you materialize Feature Views, Azure Databricks runs a serverless pipeline to compute and write feature values to offline and online destinations. This includes batch materialization jobs, streaming pipelines, and Kafka ingestion. These pipelines run on serverless compute and are charged at cost, with a 1x multiplier and no premium over the underlying serverless platform.

In the billable usage system table, materialization usage appears with `billing_origin_product` set to `FEATURE_STORE` and a serverless compute SKU (`JOBS_SERVERLESS_COMPUTE`, prefixed by your workspace tier and region). The usage is `is_serverless` and `is_photon`, and `usage_metadata` includes `data_source` (`DELTA_TABLE_SOURCE` or `KAFKA_SOURCE`) and `operation` (`FEATURE_MATERIALIZATION` or `KAFKA_INGESTION`) so you can slice cost by batch versus streaming workloads.

To reduce compute cost, group features that share an offline destination, online destination, and trigger into a single `materialize_features` call so they run in one pipeline. See [Materialize Feature Views](<../materialized_features/_index.md>). For more about how serverless compute is billed, see [Run your Lakeflow Jobs with serverless compute for workflows](<../../07_Data_Engineering/run_serverless_jobs/_index.md>).

### Feature serving endpoints

Feature serving endpoints serve precomputed and on-demand features to real-time applications. They run on Model Serving and are billed against the Model Serving SKU (`SERVERLESS_REAL_TIME_INFERENCE`), the same as custom model serving endpoints. Charges scale with the compute the endpoint provisions to handle request traffic. See [Serve feature tables](<../feature_function_serving/_index.md>) and the [Model Serving pricing page](https://www.databricks.com/product/pricing/model-serving).

### Online stores

Online stores serve features at low latency for online inference. A Azure Databricks online store is powered by Lakebase and is billed against Lakebase compute, based on the capacity units (CUs) and read replicas it provisions. Each capacity unit allocates compute, memory, and storage to the instance, and you can add read replicas for higher availability and read throughput. See [Databricks Online Feature Stores](<../online_feature_store/_index.md>) for sizing guidance, [Manage computes](<../../08_Lakebase_Postgres/manage_computes/_index.md>) for how capacity units map to compute, and the [Lakebase pricing page](https://www.databricks.com/product/pricing/lakebase).
