---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_dabs/03_Step_1_Starting_state_Provisioned"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your bundle to use Autoscaling resources - Step 1: Starting state (Provisioned)

[← Prerequisites](<02_Prerequisites.md>) · [Step 2 (Deploy 1): Adopt the Autoscaling resources →](<04_Step_2_Deploy_1_Adopt_the_Autoscal.md>) · section 3/6 of [Update your bundle to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Update an existing Databricks Asset Bundle from Lakebase Provisioned to Lakebase Autoscaling resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your starting `databricks.yml` looks something like this. The names are placeholders; use your real names. Include the `database_catalogs` and `synced_database_tables` blocks only if your bundle manages them.

```yaml
resources:
  database_instances:
    root:
      name: my-instance
      capacity: CU_2
    child:
      name: my-child
      capacity: CU_2
      parent_instance_ref:
        name: ${resources.database_instances.root.name}

  database_catalogs:
    cat:
      name: my-catalog
      database_instance_name: ${resources.database_instances.root.name}
      database_name: my_db
      create_database_if_not_exists: true

  synced_database_tables:
    orders_synced:
      name: my-catalog.default.orders_synced
      database_instance_name: ${resources.database_instances.root.name}
      logical_database_name: my_db
      spec:
        scheduling_policy: SNAPSHOT
        source_table_full_name: main.default.orders
        primary_key_columns:
          - id
        new_pipeline_spec:
          storage_catalog: main
          storage_schema: default
```
