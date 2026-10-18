---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_feature_store/02_Manage_online_stores"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Online Feature Stores - Manage online stores

[← Requirements + Create an online store](<01_Requirements_Create_an_online_stor.md>) · [Add read replicas to an online store →](<03_Add_read_replicas_to_an_online_sto.md>) · section 2/6 of [Databricks Online Feature Stores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Databricks Online Feature Stores, powered by Databricks Lakebase, serve feature data to real-time applications and model serving endpoints with low latency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following code shows how to retrieve online stores:

```python
# List all accessible online stores
stores = fe.list_online_stores()
for store in stores:
    print(f"Store: {store.name}, State: {store.state}, Capacity: {store.capacity}")

# Get information about an existing online store
store = fe.get_online_store(name="my-online-store")
if store:
    print(f"Store: {store.name}, State: {store.state}, Capacity: {store.capacity}")
```

If you created an online store using `fe.create_online_store`, you can update it using `fe.update_online_store`:

```python
# Update the capacity of an online store
# Note: this does not work for an Autoscaling instance that was created using the projects API or the UI
updated_store = fe.update_online_store(
    name="my-online-store",
    capacity="CU_4"  # Upgrade to higher capacity
)
```
