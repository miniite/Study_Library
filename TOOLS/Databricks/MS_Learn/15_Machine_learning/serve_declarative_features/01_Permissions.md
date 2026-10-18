---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_declarative_features/01_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve Feature Views - Permissions

[← overview](<_index.md>) · [Deploy a model serving endpoint →](<02_Deploy_a_model_serving_endpoint.md>) · section 1/4 of [Serve Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Serve Feature Views online using model serving endpoints and Feature Serving endpoints backed by a FeatureSpec.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To serve a feature, the principal that creates the model serving endpoint must have `SELECT` on the Unity Catalog table that backs the materialized feature. Online lookups read directly from the materialized table, so table-level `SELECT` is what grants serving access. For the privilege description, see [SELECT](<../../27_Unity_Catalog/privileges_reference/_index.md>).

Because a materialized table can hold more than one feature, granting `SELECT` on it grants access to every feature in that table, not only the one you intend to serve. Before you grant serving access, confirm that every feature sharing the table can be shared with the principal. To limit exposure, materialize sensitive features separately.

To grant this access without resolving tables by hand, use `FeatureEngineeringClient.grant_feature_serving_access`. Given a model or feature spec, it resolves each feature to its online table, grants `SELECT` (along with `USE CATALOG` and `USE SCHEMA`) on those tables to the principals you specify, and returns a report of each table and the additional features the grant exposes. Pass `dry_run=True` to preview the report before granting.

```python
from databricks.feature_engineering import FeatureEngineeringClient

fe = FeatureEngineeringClient()

# Preview the tables and the features each grant would expose.
report = fe.grant_feature_serving_access(
    grant_to=["serving-principal@example.com"],
    model_uri="models:/main.ecommerce.fraud_model/1",
    dry_run=True,
)
print(report)

# Grant SELECT on the resolved online tables.
fe.grant_feature_serving_access(
    grant_to=["serving-principal@example.com"],
    model_uri="models:/main.ecommerce.fraud_model/1",
)
```
