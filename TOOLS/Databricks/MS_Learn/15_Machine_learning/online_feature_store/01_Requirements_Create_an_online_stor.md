---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_feature_store/01_Requirements_Create_an_online_stor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Online Feature Stores - Requirements + Create an online store

[← overview](<_index.md>) · [Manage online stores →](<02_Manage_online_stores.md>) · section 1/6 of [Databricks Online Feature Stores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Databricks Online Feature Stores, powered by Databricks Lakebase, serve feature data to real-time applications and model serving endpoints with low latency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

Databricks Online Feature Stores requires Databricks Runtime 16.4 LTS ML or above. You can also use [serverless compute](<../../18_Compute/serverless.md>).

To use Databricks Online Feature Stores, you must first install the package. The following lines of code must be executed each time a notebook is run:

```python
%pip install databricks-feature-engineering>=0.13.0
dbutils.library.restartPython()
```

When you create an online store, you provision a highly available managed infrastructure for real-time feature serving. The `create_online_store` API creates a Lakebase Autoscaling instance. For details about Lakebase Autoscaling, see [Lakebase Postgres](<../../08_Lakebase_Postgres/projects.md>).

To manage costs, [delete online stores](#delete-an-online-store) when not in use for development and testing.

To create a new online feature store:

```python
from databricks.feature_engineering import FeatureEngineeringClient

# Initialize the client
fe = FeatureEngineeringClient()

# Create an online store with specified capacity
fe.create_online_store(
    name="my-online-store", # maximum of 63 bytes
    capacity="CU_2"  # Valid options: "CU_1", "CU_2", "CU_4", "CU_8"
)
```

The `capacity` setting controls how much compute your online store can use. Its value is a Lakebase Compute Unit (CU). For the available compute sizes and what a CU includes, see [Available compute sizes](<../../08_Lakebase_Postgres/manage_computes/_index.md>).

For information about permissions for Lakebase Autoscaling instances, see [Grant project permissions](<../../08_Lakebase_Postgres/manage_project_permissions/_index.md>).

### Encryption with customer-managed keys

Online feature stores support encryption at rest with a customer-managed key (CMK) due to underlying support from Lakebase Autoscaling. No Lakebase or Feature Store configuration is required; CMK applies automatically for relevant workspaces.

CMK applies automatically when all of the following are true:

- The workspace has a customer-managed key configured for managed services. See [Customer-managed keys for Lakebase](<../../08_Lakebase_Postgres/customer_managed_keys.md>).
- The online feature store is backed by a Lakebase Autoscaling project. All online feature stores created with `fe.create_online_store` after March 23, 2026 use Lakebase Autoscaling.
- The backing Lakebase project was created after CMK support became available in your region. Lakebase projects created before that are not encrypted with a CMK even if the workspace later enables one.

The Lakebase project backing an online feature store has the same name as the online store. To find it, click the ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) apps switcher in the top right corner of your workspace to open the Lakebase App and locate the project with that name. To confirm the store is encrypted with your CMK, check the **Customer-managed keys** status card on that project. See [Check encryption status](<../../08_Lakebase_Postgres/customer_managed_keys.md#check-status>).
