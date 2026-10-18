---
id: "TOOLS/Databricks/MS_Learn/21_Tables/predictive_optimization/02_Enable_predictive_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Predictive optimization for Unity Catalog managed tables - Enable predictive optimization

[← What operations does predictive optimization run?](<01_What_operations_does_predictive_op.md>) · [Check why predictive optimization skipped a table →](<03_Check_why_predictive_optimization.md>) · section 2/3 of [Predictive optimization for Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Predictive optimization automatically runs `OPTIMIZE`, `VACUUM`, and `ANALYZE` on Unity Catalog managed Delta Lake and Apache Iceberg tables on Azure Databricks, eliminating manual maintenance and reducing storage costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization](https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable predictive optimization for an account, a catalog, a schema, or a table. All Unity Catalog managed tables inherit the account value by default. You can override the account default at the catalog, schema, or table level.

You must have the following privileges to enable or disable predictive optimization:

| Unity Catalog object | Privilege |
| --- | --- |
| Account | Account admin |
| Catalog | Catalog owner, or a user with `MANAGE` privilege on the catalog |
| Schema | Schema owner, or a user with `MANAGE` privilege on the schema |
| Table | Table owner, or a user with `MANAGE` privilege on the table |

### Enable or disable predictive optimization for your account

An account admin can enable predictive optimization for all metastores in an account. Catalogs and schemas inherit this setting by default, but you can override it at either level.

1. Go to the accounts console.
2. Navigate to **Settings**, then **Feature enablement**.
3. Select the option you want (for example, **Enabled**) next to **Predictive optimization**.

Note

- Metastores in regions that don't support predictive optimization aren't enabled.
- Disabling predictive optimization at the account level does not disable it for catalogs or schemas that have specifically enabled it.

### Enable or disable predictive optimization for a catalog, schema, or table

Predictive optimization uses an inheritance model. When enabled for a catalog, schemas in that catalog inherit the setting, and tables within an enabled schema inherit it as well. You can explicitly enable or disable predictive optimization for a catalog, schema, or table to override this behavior.

Note

You can disable predictive optimization at the catalog, schema, or table level before enabling it at the account level. If predictive optimization is later enabled at the account level, it remains blocked for objects that have specifically disabled it.

Use the following syntax to enable, disable, or reset predictive optimization to inherit from the parent object:

```sql
ALTER CATALOG [catalog_name] { ENABLE | DISABLE | INHERIT } PREDICTIVE OPTIMIZATION;
ALTER { SCHEMA | DATABASE } schema_name { ENABLE | DISABLE | INHERIT } PREDICTIVE OPTIMIZATION;
ALTER TABLE table_name { ENABLE | DISABLE | INHERIT } PREDICTIVE OPTIMIZATION;
```

See [ALTER TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table).

## Verify whether predictive optimization is enabled

The `Predictive Optimization` field is a Unity Catalog property that shows whether predictive optimization is enabled. If the setting is inherited from a parent object, the field value indicates this.

Use the following syntax to check the status:

```sql
DESCRIBE (CATALOG | SCHEMA | TABLE) EXTENDED name
```
