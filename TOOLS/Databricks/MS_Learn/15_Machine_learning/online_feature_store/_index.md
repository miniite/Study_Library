---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_feature_store"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Online Feature Stores

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks Online Feature Stores, powered by Databricks Lakebase, serve feature data to real-time applications and model serving endpoints with low latency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Online Feature Stores are a high-performance, scalable solution for serving feature data to online applications and real-time machine learning models. Powered by Databricks Lakebase, Online Feature Stores provide low-latency access to feature data at a high scale while maintaining consistency with your offline feature tables.

The primary use cases for Online Feature Stores include:

- [Serving features to real-time applications](<../feature_function_serving/_index.md>) like recommendation systems, fraud detection, and personalization engines using Feature Serving Endpoints.
- [Automatic feature lookup for real-time inference in model serving endpoints](<../online_workflows.md>).

New Online Feature Stores are now created as Lakebase Autoscaling projects. For details and differences, see [Lakebase unification on Autoscaling](<../../08_Lakebase_Postgres/upgrade_to_autoscaling/_index.md>).

## Sections (read in order)

1. [Requirements + Create an online store](<01_Requirements_Create_an_online_stor.md>)
2. [Manage online stores](<02_Manage_online_stores.md>)
3. [Add read replicas to an online store](<03_Add_read_replicas_to_an_online_sto.md>)
4. [Publish a feature table to an online store](<04_Publish_a_feature_table_to_an_onli.md>)
5. [Limitations](<05_Limitations.md>)
6. [Troubleshooting](<06_Troubleshooting.md>)
