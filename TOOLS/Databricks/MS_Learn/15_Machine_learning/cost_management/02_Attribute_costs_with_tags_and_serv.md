---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/cost_management/02_Attribute_costs_with_tags_and_serv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Store cost management - Attribute costs with tags and serverless usage policies

[← How Feature Store is billed](<01_How_Feature_Store_is_billed.md>) · [Monitor usage and costs →](<03_Monitor_usage_and_costs.md>) · section 2/4 of [Feature Store cost management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how Feature Store charges for materialization, feature serving, and online stores, and how to monitor and optimize those costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To try it, reach out to your Azure Databricks contact.

When you create a materialization or a [Stream](<../streams/_index.md>), pass custom tags, a serverless usage policy, or both. Azure Databricks applies them to the job or Lakeflow pipeline it creates, so its spend carries your attribution in the billable usage system table. To create a policy and get its ID, see  [Create a serverless usage policy](<../../25_Administration/budget_policies.md#create-usage-policy>).

Both values are applied when the job or pipeline is created. To attribute existing compute differently, create a new materialization or Stream.

### Attribute materialization compute

Pass `tags`, `budget_policy_id`, or both to `materialize_features`:

```python
materialized = fe.materialize_features(
    features=features,
    offline_config=offline_config,
    trigger=trigger,
    tags={"team": "ml-platform", "project": "churn"},
    budget_policy_id="555e8888-e999-4444-a777-446655440000",
)
```

For the full signature, see [Materialize Feature Views](<../materialized_features/_index.md>).

### Attribute managed ingestion compute

For a Stream, set `tags` and `budget_policy_id` on the `IngestionConfig` you pass to `create_stream`:

```python
from databricks.feature_engineering.entities import IngestionConfig, IngestionDestination

ingestion_config = IngestionConfig(
    ingestion_destination=IngestionDestination(
        delta_table_name="my_catalog.my_schema.events_ingestion"
    ),
    tags={"team": "ml-platform", "project": "churn"},
    budget_policy_id="555e8888-e999-4444-a777-446655440000",
)
```

For the remaining ingestion options, see [Set up a Stream](<../streams/_index.md>).

### Compute the attribution applies to

The tags and the serverless usage policy apply to the compute that materializes features or ingests Stream data: the batch materialization job, the streaming Lakeflow pipeline and the job that orchestrates it, and a Stream's ingestion Lakeflow pipeline with its forward-fill and backfill jobs. When you materialize to a new online table, they also apply to the Lakeflow pipeline that keeps that table in sync.

They do not apply to the online store itself. To attribute an online store's own compute, set a serverless usage policy on the store. See [Databricks Online Feature Stores](<../online_feature_store/_index.md>).

### Limitations

- Materializing to an online table that already exists applies neither `tags` nor `budget_policy_id`, and returns no error. The Lakeflow pipeline that keeps that table in sync retains the tags it was created with. To change attribution, materialize to a new online table.
- You can pass at most 25 tags.
- A tag key can be up to 127 characters and a tag value up to 65,535 characters. Neither can be empty.
- A tag key cannot begin with `databricks:`. That prefix is reserved, and the check ignores case.
