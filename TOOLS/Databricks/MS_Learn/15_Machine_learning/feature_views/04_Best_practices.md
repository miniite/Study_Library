---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views/04_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views - Best practices

[← Model training and inference](<03_Model_training_and_inference.md>) · [Common patterns →](<05_Common_patterns.md>) · section 4/6 of [Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Define and compute features using Databricks Feature Views with time-windowed aggregations, column selections, and request-time data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Feature naming

- Use descriptive names for business-critical features.
- Follow consistent naming conventions across teams.
- Use [auto-generated names](<../feature_views_api_reference/_index.md>) as you begin developing features.

### Time windows

- Align window boundaries with business cycles (daily, weekly).
- Shorter windows capture recent trends but can be noisy. Longer windows produce more stable feature distributions but might miss recent behavioral shifts. Choose based on how quickly the underlying signal changes for your use case. For example, a 7-day window smooths out daily fluctuations and produces consistent model inputs, while a 1-hour window reacts quickly to behavioral changes but might introduce variance that degrades model performance. If your model's accuracy degrades when the distribution shifts, use a longer window to stabilize inputs.
- Tumbling and sliding windows are more scalable than rolling (continuous) windows. Start with sliding windows for most use cases.

### Performance

- Materialize features from the same data source in a single `materialize_features` call to minimize data scans.
- Use the same granularity (for example, all 1-hour or all 1-day slide durations) for features on the same data source to enable better grouping during materialization.

### Entity columns vs. filter conditions

Use this decision guide when working with features from the same source table:

**Use `entity` (on `create_feature`) when you need different aggregation levels:**

- **Customer-level features** (one row per customer): `entity=["customer_id"]`
- **Customer-merchant features** (multiple rows per customer): `entity=["customer_id", "merchant_id"]`
- **Different aggregation levels can share the same `DeltaTableSource`**: specify different `entity` values on each feature definition

**Use `filter_condition` (on `DeltaTableSource`) when you need to filter rows at the same aggregation level:**

- **High-value transactions only**: `filter_condition="amount > 100"`
  (still aggregated per customer)
- **Completed orders only**: `filter_condition="status = 'completed'"`
  (still aggregated per customer)

**Rule of thumb:** If your change would result in a different number of rows per entity value, use different `entity` values on your feature definitions. If you're just filtering which rows contribute to the same aggregation, use `filter_condition` on the source.
