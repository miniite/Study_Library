---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/05_Step_4_Create_catalogs_and_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Step 4: Create catalogs and schemas

[← Step 3: Create Unity Catalog-compliant compute](<04_Step_3_Create_Unity_Catalog_compli.md>) · [Step 5: Grant privileges to users →](<06_Step_5_Grant_privileges_to_users.md>) · section 5/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Catalogs are the primary unit of data isolation in Unity Catalog. All schemas, tables, volumes, views, and functions live in catalogs.

### When to create a new catalog

New workspaces are automatically provisioned with a workspace catalog — by default, this catalog is named after your workspace. To check whether you have a workspace catalog, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar and look for a catalog matching your workspace name. If it exists, you might not need to create additional catalogs right away.

Over time, consider creating new catalogs as your usage grows, organized around logical boundaries such as:

- **Teams or business units**: separate catalogs for engineering, finance, and marketing
- **Environments**: separate `dev`, `staging`, and `prod` catalogs to isolate development from production data
- **Projects**: a dedicated catalog per major data product or initiative

If your organization's data boundaries are already well-defined, you can create catalogs now.

### Create a catalog

To create a catalog, run the following SQL.

```sql
CREATE CATALOG IF NOT EXISTS <catalog-name>;
```

Note

Managed data in this catalog is stored in the metastore's default managed storage location. To use a different location, specify a `MANAGED LOCATION`. See [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).

Then, create a schema to organize your tables and other data objects:

```sql
CREATE SCHEMA IF NOT EXISTS <catalog-name>.<schema-name>;
```

For detailed instructions and how to use Catalog Explorer, see [Create catalogs](<../../06_Data_guides/create_catalog/_index.md>) and [Create schemas](<../../06_Data_guides/create_schema.md>).
